---
layout: post
title: O que é GitOps
description: 'Se a infraestrutura já é código, por que ainda aplicamos mudanças na mão? O GitOps propõe que o repositório Git seja a única fonte de verdade do ambiente e que um agente se encarregue de manter o cluster igual ao que está declarado lá. Vamos entender os princípios, o que muda no dia a dia e onde a coisa costuma doer.'
date: '2026-12-09 20:00:00'
tags: [gitops, devops, kubernetes, argocd, automação]
url: /o-que-e-gitops/
images: []
resources:
- name: "featured-image"
  src: "featured-image.jpg"
author: Sidnei Weber
---

Infraestrutura como código já é rotina há um bom tempo: escrevemos playbooks, manifestos e módulos Terraform, versionamos tudo no Git e revisamos em pull request. Só que, na hora de aplicar, muita gente ainda faz o mesmo de sempre — alguém roda o `apply` da própria máquina, ou um job de CI com credenciais de administrador empurra a mudança para o cluster.

O problema não é o comando em si, é o que acontece depois dele. Ninguém garante que o que está rodando em produção continua sendo o que está no repositório. Alguém entra para "resolver rápido" um incidente, edita um deployment na mão, e a partir dali o Git virou ficção.

O GitOps é a resposta a esse problema: em vez de empurrar mudanças para o ambiente, você descreve o estado desejado no Git e deixa um agente dentro do cluster puxar e reconciliar continuamente. O repositório deixa de ser documentação e passa a ser a única fonte de verdade.

## Os quatro princípios

O [OpenGitOps](https://opengitops.dev/), projeto da CNCF que padronizou a definição, resume o modelo em quatro princípios:

1. **Declarativo** — o estado desejado do sistema é descrito de forma declarativa, não como uma sequência de passos. Você diz *o que* quer, não *como* chegar lá.
2. **Versionado e imutável** — esse estado fica armazenado de um jeito que preserva o histórico completo e imutável. Na prática, Git.
3. **Puxado automaticamente** — agentes de software puxam as mudanças aprovadas do repositório automaticamente, sem alguém rodando comando.
4. **Reconciliado continuamente** — os agentes observam o estado real, comparam com o desejado e corrigem a diferença o tempo todo.

O quarto princípio é o que separa GitOps de "CI que roda `kubectl apply`". Um pipeline tradicional aplica e vai embora; o agente de GitOps fica olhando. Se alguém editar o recurso na mão, ele desfaz a alteração — ou pelo menos avisa que existe *drift*.

Esse "ou" não está ali por acaso: corrigir ou só avisar costuma ser uma escolha de configuração. No Argo CD, por exemplo, quem decide é a opção `selfHeal`. Com ela ligada, qualquer alteração manual é desfeita em segundos; desligada, o agente só marca a aplicação como `OutOfSync` e espera alguém decidir. Vamos ver as duas coisas acontecendo no exemplo prático mais adiante.

## Push vs pull

A diferença mais concreta em relação ao CI/CD tradicional está em quem inicia a operação.

| | Pipeline tradicional (push) | GitOps (pull) |
| --- | --- | --- |
| Quem aplica | O runner de CI, de fora do cluster | Um agente rodando dentro do cluster |
| Credenciais | O CI precisa de acesso de escrita ao cluster | O cluster precisa de acesso de leitura ao repositório |
| Drift | Não é detectado | Detectado e corrigido continuamente |
| Rollback | Rodar o pipeline anterior de novo | `git revert` |
| Auditoria | Logs do CI | Histórico do Git |

A inversão das credenciais é um ganho de segurança que passa despercebido no começo. No modelo push, o servidor de CI acumula credenciais de administrador de todos os ambientes — é um alvo e tanto. No modelo pull, o cluster só precisa conseguir ler o repositório, e nenhuma ferramenta externa recebe permissão de escrita nele.

## Como isso funciona na prática

O fluxo do dia a dia fica assim:

1. Você abre um pull request alterando um manifesto — subir a versão da imagem, aumentar as réplicas, mudar um limite de memória.
2. O PR passa pela revisão normal: validação automática, política, aprovação de outra pessoa.
3. O merge acontece. **Esse é o único ponto de "deploy" do processo.**
4. O agente detecta o novo commit, compara com o que está rodando e aplica a diferença.
5. O agente continua comparando dali em diante.

Repare que o deploy deixou de ser uma ação e virou uma consequência. Não existe mais "quem tem permissão de fazer deploy em produção" — existe "quem tem permissão de aprovar um merge no repositório de produção", que é uma pergunta muito mais fácil de responder e auditar.

Uma separação comum é manter dois repositórios: um com o código da aplicação e outro com os manifestos de infraestrutura. O pipeline da aplicação constrói e publica a imagem, e então abre um PR (ou faz um commit) no repositório de manifestos atualizando a tag. É o que mantém o build fora do caminho crítico do deploy.

{{< mermaid >}}
flowchart LR
    A[Repositório da aplicação] -->|CI: build| B[(Registry de imagens)]
    A -->|CI: PR atualizando a tag| C[Repositório de manifestos]
    C -->|pull| D[Agente GitOps]
    B -->|pull da imagem| E[Cluster]
    D -->|reconcilia| E
{{< /mermaid >}}

## Ferramentas

No ecossistema Kubernetes, duas ferramentas dominam e ambas são projetos graduados da CNCF:

* **Argo CD** — tem uma interface web muito boa para visualizar a árvore de recursos e o estado de sincronização, o que ajuda bastante na adoção. Trabalha com o conceito de `Application` e é o caminho mais comum para quem está começando.
* **Flux CD** — mais enxuto e orientado a controladores. Se integra bem com quem já pensa tudo em termos de CRDs e prefere não ter mais uma UI para manter.

A escolha entre os dois raramente é o gargalo do projeto. O que costuma travar é a organização dos repositórios e o tratamento de segredos.

Fora do Kubernetes o modelo também se aplica — Atlantis para Terraform e Crossplane para provisionar recursos de nuvem via CRDs são exemplos — mas é dentro do cluster que a reconciliação contínua funciona com menos atrito, porque o Kubernetes já é declarativo e já tem *controllers* fazendo exatamente isso.

## Exemplo prático com Argo CD

Para ver a reconciliação funcionando, basta um cluster local com o [kind](https://kind.sigs.k8s.io/) e o repositório de exemplos do próprio Argo CD. Os passos abaixo foram testados com kind v0.33 e Argo CD v3.6.

Crie o cluster e instale o Argo CD:

```bash
kind create cluster --name gitops
kubectl create namespace argocd
kubectl apply -n argocd --server-side \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd rollout status deploy/argocd-repo-server
```

Agora declare uma `Application`. Ela diz ao Argo CD qual repositório observar, qual diretório usar e onde aplicar:

```yaml
# guestbook-app.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: guestbook
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/argoproj/argocd-example-apps.git
    targetRevision: HEAD
    path: guestbook
  destination:
    server: https://kubernetes.default.svc
    namespace: guestbook
  syncPolicy:
    automated:
      prune: true     # remove do cluster o que for removido do Git
      selfHeal: true  # desfaz alterações manuais
    syncOptions:
      - CreateNamespace=true
```

```bash
kubectl apply -f guestbook-app.yaml
kubectl -n argocd get application guestbook
```

Em alguns segundos a aplicação aparece como `Synced` e `Healthy`, e o deployment `guestbook-ui` está rodando com 1 réplica, que é o que está no repositório. Ninguém rodou `kubectl apply` nos manifestos da aplicação; o Argo CD foi buscar.

Agora faça o papel da pessoa que "resolve rápido" em produção:

```bash
kubectl -n guestbook scale deployment guestbook-ui --replicas=3
kubectl -n guestbook get deploy guestbook-ui -w
```

Em cerca de dois segundos as réplicas voltam para 1. Dá para ir além e apagar o deployment com `kubectl -n guestbook delete deployment guestbook-ui`: ele é recriado logo em seguida.

Para ver o outro comportamento, desligue o `selfHeal` e repita o scale:

```bash
kubectl -n argocd patch application guestbook --type merge \
  -p '{"spec":{"syncPolicy":{"automated":{"selfHeal":false}}}}'
kubectl -n guestbook scale deployment guestbook-ui --replicas=3
kubectl -n argocd get application guestbook
```

Dessa vez as 3 réplicas ficam, mas a aplicação passa a aparecer como `OutOfSync`. O drift foi detectado e está visível para todo mundo, só não foi corrigido sozinho.

Se quiser acompanhar pela interface web, pegue a senha inicial do usuário `admin` e faça um port-forward:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath='{.data.password}' | base64 -d; echo
kubectl -n argocd port-forward svc/argocd-server 8080:443
```

e acesse `https://localhost:8080`. Ao terminar, `kind delete cluster --name gitops` remove tudo.

## Onde costuma doer

O GitOps resolve problemas reais, mas cria outros que vale conhecer antes:

**Segredos não vão para o Git.** Esse é o primeiro obstáculo de todo mundo. As saídas usuais são Sealed Secrets (criptografa de um jeito que só o cluster de destino descriptografa), SOPS (criptografia no próprio arquivo, com chave em um KMS) ou o External Secrets Operator (o segredo fica no Vault/Secrets Manager e o cluster só busca a referência). Escolha uma antes de começar, não depois.

**Estrutura de repositório.** Quantos repositórios, quantos ambientes, como evitar duplicar manifestos entre dev, homologação e produção. Kustomize e Helm resolvem a parte técnica, mas a decisão de organização é sua e é cara de mudar depois.

**Drift nem sempre é inimigo.** Autoscaler mexendo em réplicas, operadores alterando recursos, webhooks injetando sidecars — tudo isso gera diferença legítima entre o Git e o cluster. É preciso configurar o que deve ser ignorado, senão o agente entra em uma briga eterna com o resto do ambiente.

**O incidente às três da manhã.** Se a regra é "só entra pelo Git", o que fazer quando o repositório está fora do ar ou o merge está travado? Vale ter um procedimento de emergência combinado — e a certeza de que a alteração manual será desfeita quando o agente reconciliar.

**Estado não é só o que está declarado.** Migração de banco de dados, por exemplo, não se resolve com reconciliação. GitOps cuida bem do que é declarativo; o resto continua precisando de orquestração.

## Vale a pena?

Para ambientes cloud-native com algum volume de mudanças, sim. Os ganhos aparecem rápido: rollback vira `git revert`, o histórico de "quem mudou o quê e por quê" já existe sem esforço extra, ambientes novos sobem a partir do mesmo repositório, e recuperação de desastre deixa de depender de alguém lembrar o que estava configurado.

Para um único cluster pequeno com duas ou três aplicações e pouca mudança, a camada extra pode não se pagar no começo — mas a estrutura de repositório que você monta agora é a mesma que vai precisar quando crescer.

O ponto mais importante é entender que GitOps não é uma ferramenta que se instala. É um acordo da equipe de que o ambiente só muda pelo Git. A ferramenta apenas garante que o acordo seja cumprido.

## Referências

* [OpenGitOps — princípios](https://opengitops.dev/)
* [Build a fully automated DevOps pipeline with GitOps — Anita Ihuman](https://medium.com/@Anita-ihuman/build-a-fully-automated-devops-pipeline-with-gitops-5dbf490b06c9)
* [Documentação do Argo CD](https://argo-cd.readthedocs.io/)
* [Documentação do Flux CD](https://fluxcd.io/flux/)
