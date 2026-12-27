# workflows

Workflows reutilizáveis dos repositórios de `argel-sosa90`.

## `build-push-deploy.yml`

Build da imagem Docker no runner do GitHub (ou na VPS, ver
[`runner/`](runner/README.md)), push para
`registry.asolutions.dev` (tags `latest` e `sha-<commit>`) e deploy no Dokploy
pelo webhook. Sem cache de build, para não consumir a cota do plano gratuito.

Os segredos vêm do **Infisical**, projeto `ci`, environment `prod`, autenticando
por **OIDC** (nenhum segredo fica nos secrets do GitHub):

| Pasta | Chaves |
|---|---|
| `/` | `REGISTRY_USERNAME`, `REGISTRY_PASSWORD` |
| `/<nome do repositório>` | `DOKPLOY_WEBHOOK_URL` (um por serviço, se houver mais de um) |

### Uso

`.github/workflows/deploy.yml` no repositório do app:

```yaml
name: Deploy

on:
  push:
    branches: [main]
    # Só builda quando muda algo que entra na imagem (ver abaixo)
    paths:
      - 'src/**'
      - 'package.json'
      - 'package-lock.json'
      - 'Dockerfile'
      - '.github/workflows/deploy.yml'
  workflow_dispatch:

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    uses: argel-sosa90/workflows/.github/workflows/build-push-deploy.yml@main
    with:
      image: hostinger-lite
```

### Filtro de caminhos

O `paths` fica no workflow do app, porque é ele que reage ao push. Para
decidir o que entra:

- Dockerfile com `COPY` explícitos: liste exatamente o que ele copia, mais o
  `Dockerfile`, o `.dockerignore` e o próprio workflow
- Dockerfile com `COPY . .`: use `'**'` e exclua o que comprovadamente não
  afeta o build (`!*.md`, `!docs/**`, `!openspec/**`, `!test/**`,
  `!.claude/**`…). Exclua `!.github/**` e inclua de volta o próprio workflow
  logo depois: no GitHub, a ordem dos padrões importa e o último que casa vence

Na dúvida, deixe o arquivo disparar o build. O `workflow_dispatch` permite
rodar à mão quando for preciso.

### Mais de uma imagem

Repositório com mais de uma imagem (ex.: bills-manager): um workflow por
imagem, cada um com o seu `paths` e o webhook da sua application. Os exemplos
abaixo omitem o `on:` e o `permissions:`, que seguem o modelo acima:

`.github/workflows/deploy-backend.yml`:

```yaml
jobs:
  backend:
    uses: argel-sosa90/workflows/.github/workflows/build-push-deploy.yml@main
    with:
      image: bills-manager-backend
      dockerfile: backend/Dockerfile
      webhook-key: DOKPLOY_WEBHOOK_URL_BACKEND
```

`.github/workflows/deploy-frontend.yml`:

```yaml
jobs:
  frontend:
    uses: argel-sosa90/workflows/.github/workflows/build-push-deploy.yml@main
    with:
      image: bills-manager-frontend
      context: frontend
      build-args: VITE_BACKEND_URL=https://api.bills.asolutions.dev
      webhook-key: DOKPLOY_WEBHOOK_URL_FRONTEND
```

| Input | Padrão | Descrição |
|---|---|---|
| `image` | (obrigatório) | Nome da imagem no registry |
| `context` | `.` | Contexto do build |
| `dockerfile` | `<context>/Dockerfile` | Caminho do Dockerfile |
| `build-args` | vazio | Um `KEY=valor` por linha |
| `secret-path` | `/<nome do repositório>` | Pasta do repositório no projeto `ci` |
| `webhook-key` | `DOKPLOY_WEBHOOK_URL` | Chave do webhook dentro da pasta |

O `permissions` com `id-token: write` no repositório que chama é obrigatório:
sem ele, o workflow não consegue o token OIDC para entrar no Infisical.

Todo build recebe também `APP_RELEASE=<SHA curto do commit>`, sem precisar
passar nada: o contexto do build não leva o `.git`, e é a versão que o app usa
nos eventos do GlitchTip (`<serviço>@<sha>`). Para usar, declare
`ARG APP_RELEASE` no estágio de build do Dockerfile; quem não declara não é
afetado. Um `APP_RELEASE` em `build-args` vence o automático.

## No Dokploy

O Dokploy faz login no registry pelo registro global da organização
(Settings → Registry), então nenhum serviço guarda credencial. Duas formas
validadas:

- **Application com provider Docker** (preferida): imagem
  `registry.asolutions.dev/<image>:latest` e **usuário e senha em branco**. O
  Dokploy roda `docker pull` a cada deploy com o login global. O webhook é o
  *Deploy webhook* da application, e cada application tem o seu (por isso o
  bills-manager usa `webhook-key` diferentes).
- **Compose (Raw)**, como o hostinger-lite. Exige `pull_policy: always` no
  serviço: o deploy de compose do Dokploy (v0.30.8) roda `up -d` sem `--pull` e,
  sem isso, reusa a imagem que já está no servidor. Use o provider Raw: com o
  provider GitHub, o webhook exige o payload de push do GitHub.

## Configuração (uma vez)

1. **Este repositório** é privado, então libere o uso pelos outros: *Settings →
   Actions → General → Access → "Accessible from repositories owned by the
   user"*.
2. **Infisical:** identidade de organização `github-actions` com **OIDC Auth**

   | Campo | Valor |
   |---|---|
   | OIDC Discovery URL | `https://token.actions.githubusercontent.com` |
   | Issuer | `https://token.actions.githubusercontent.com` |
   | Audiences | `https://github.com/argel-sosa90` (padrão do token do GitHub) |
   | Claims | `repository_owner_id` = `204069241` e `ref` = `refs/heads/main` |
   | Subject | em branco |

   A restrição fica nas claims, não no subject: repositórios criados depois de
   15/07/2026 usam um subject com IDs numéricos
   (`repo:argel-sosa90@<id>/<repo>@<id>:…`), e um curinga no nome do dono
   (`argel-sosa90*`) aceitaria também outras contas, como `argel-sosa90x`. O
   `repository_owner_id` é imutável. Com isso, só pushes na `main` de
   repositórios desta conta autenticam.

   Papel **Viewer** só no projeto `ci`.
3. `INFISICAL_IDENTITY_ID` (ID da identidade) e `INFISICAL_PROJECT_ID` (ID do
   projeto `ci`) ficam no topo de `build-push-deploy.yml`. Não são segredos.

## Atualizações

As actions usam a major mais recente (`@vN`). O `Infisical/secrets-action` não
publica tag de major: está fixado na última versão e precisa ser atualizado à
mão quando sair uma nova.
