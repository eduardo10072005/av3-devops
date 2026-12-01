# Projeto AV3 — Catálogo de Filmes (CRUD na Aiven + Terraform)

**Equipe:** Eduardo da Silva Conceição Costa , Breno foizer , Mateus Cruz
**Tema:** Catálogo de Filmes
**URL da Aplicação:** [https://av3-devops.onrender.com](https://av3-devops.onrender.com)

## Sobre o Projeto
Esta é uma aplicação CRUD (Create, Read, Update, Delete) para gerenciar um catálogo de filmes. A aplicação foi construída em Flask (Python) e utiliza um banco de dados PostgreSQL gerenciado na Aiven. Toda a infraestrutura é provisionada como código (IaC) usando Terraform e executada através de pipelines do GitHub Actions.

- **GitHub:** Armazena o código e os segredos (Secrets).
- **GitHub Actions:** Roda os testes, executa o Terraform (com aprovação manual) e faz o deploy no Render.
- **Aiven:** Hospeda o banco de dados PostgreSQL (Plano Free).
- **Render:** Hospeda a aplicação Flask em produção.

## Estrutura do Repositório

├── terraform/ # Infraestrutura na Aiven
├── app/ # Aplicação Flask (CRUD) e testes
│ ├── app.py db.py # rotas e acesso ao banco
│ ├── templates/ static/
│ └── tests/test_app.py
├── .github/workflows/ # Pipelines de CI/CD
├── docs/ # Documentação (ADR e Arquitetura)
└── CHECKLIST.md # Critérios de aceite


## Como Reproduzir o Projeto (Passo a Passo)

### 1. Pré-requisitos
- Conta no GitHub (repositório público).
- Conta na Aiven (plano gratuito, sem cartão).
- Conta no GitLab (para o state remoto).
- Conta no Render (plano gratuito).

### 2. Configurar a Aiven e o GitLab
1.  **Aiven:** Crie um projeto e gere um **API Token**. Anote o nome do plano gratuito (ex: `Free-1-1gb`) e a região (ex: `do-nyc`).
2.  **GitLab:** Crie um projeto vazio e anote o **Project ID**. Gere um **Access Token** com escopo `api`.

### 3. Configurar o GitHub
Vá em **Settings → Secrets and variables → Actions**:

**Secrets:**
- `AIVEN_API_TOKEN`: Token da Aiven.
- `AIVEN_PROJECT`: Nome do projeto na Aiven.
- `TF_STATE_ADDRESS`: `https://gitlab.com/api/v4/projects/<PROJECT_ID>/terraform/state/equipe-01`
- `TF_STATE_USERNAME`: Seu usuário do GitLab.
- `TF_STATE_PASSWORD`: Token do GitLab.
- `RENDER_DEPLOY_HOOK_URL`: Deploy hook do Render.
- `APP_HEALTHCHECK_URL`: URL pública do app no Render.

**Variables:**
- `PG_PLAN`: `Free-1-1gb` (ou o nome exato do plano).
- `CLOUD_NAME`: `do-nyc` (ou a região exata).
- `SERVICE_NAME`: `equipe-01-pg`.

### 4. Criar o Environment de Aprovação
Em **Settings → Environments**, crie `production` e marque **Required reviewers** com o seu usuário.

### 5. Criar o Banco (Checkpoint 1)
Aba **Actions → Terraform - Apply → Run workflow**. Aprove o job quando o GitHub pedir.

### 6. Publicar no Render (Checkpoint 2)
1.  Crie um **Web Service** apontando para o repositório.
2.  **Language:** Docker, **Root Directory:** `app`.
3.  **Environment Variable:** `AIVEN_DB_URL` (URI do banco da Aiven, trocando `defaultdb` por `appdb`).
4.  **Health Check Path:** `/healthz`.
5.  Desative o Auto-Deploy (o deploy será feito pelo GitHub Actions).

## Decisões de Arquitetura
- **ADR-001:** Utilização do PostgreSQL gerenciado na Aiven em vez de um banco auto-gerenciado, visando reduzir a carga operacional e atender à restrição de custo zero. (Detalhes em `docs/adr-001.md`).

## Testes
Os testes automatizados são executados via GitHub Actions a cada push na branch `main`. Eles sobem um PostgreSQL de teste e validam as operações de CRUD e o endpoint `/healthz`.

## Como Destruir a Infraestrutura
Após a avaliação, vá em **Actions → Terraform - Destroy (manual) → Run workflow**, digite `DESTRUIR` e aprove.
