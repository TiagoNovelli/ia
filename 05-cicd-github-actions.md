# 🚀 CI/CD — GitHub Actions

> **Conceito central:** CI/CD automatiza o processo de testar, construir e publicar seu código. Em vez de fazer deploy manualmente, cada push no GitHub dispara um pipeline automático que garante qualidade e entrega contínua.

---

## O que é CI/CD?

**CI — Integração Contínua (Continuous Integration)**
- Roda testes automaticamente a cada push
- Garante que o código novo não quebrou nada

**CD — Entrega/Deploy Contínuo (Continuous Delivery/Deployment)**
- Constrói e publica a aplicação automaticamente
- Zero intervenção manual para ir a produção

### Sem CI/CD
```
Dev escreve código
       ↓
"Funciona na minha máquina"
       ↓
Deploy manual (SSH, FTP, etc.)
       ↓
Produção quebrada às 23h
       ↓
Pânico
```

### Com CI/CD
```
Dev faz push no GitHub
       ↓
GitHub Actions roda automaticamente:
  ✅ Testes passam?
  ✅ Build funciona?
  ✅ Docker image criada?
       ↓
Deploy automático em produção
       ↓
Notificação: "Deploy realizado com sucesso"
```

---

## GitHub Actions — Conceitos

### Estrutura de um workflow
```yaml
# .github/workflows/nome-do-workflow.yml

name: Nome do Workflow          # aparece na aba Actions do GitHub

on:                             # GATILHOS — quando executar
  push:
    branches: [main]
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 9 * * 1'        # toda segunda às 9h

jobs:                           # JOBS — grupos de tarefas
  nome-do-job:
    runs-on: ubuntu-latest      # máquina virtual

    steps:                      # STEPS — passos do job
      - name: Checkout código
        uses: actions/checkout@v4

      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - name: Instalar dependências
        run: pip install -r requirements.txt

      - name: Rodar testes
        run: pytest tests/ -v
```

### Anatomia
```
Workflow (.yml)
  └── Jobs (rodam em paralelo por padrão)
        └── Steps (rodam em sequência dentro do job)
              ├── uses: (usa uma action pronta)
              └── run: (executa comando shell)
```

---

## Workflow: Testes Automáticos (CI)

```yaml
# .github/workflows/ci.yml
name: CI — Testes

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  testes:
    runs-on: ubuntu-latest
    
    strategy:
      matrix:
        python-version: ['3.10', '3.11', '3.12']  # testa em 3 versões
    
    steps:
      - name: 📥 Checkout
        uses: actions/checkout@v4

      - name: 🐍 Setup Python ${{ matrix.python-version }}
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
          cache: 'pip'  # cache de dependências

      - name: 📦 Instalar dependências
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
          pip install pytest pytest-cov

      - name: ✅ Rodar testes
        run: pytest tests/ -v --cov=app --cov-report=xml

      - name: 📊 Upload cobertura
        uses: codecov/codecov-action@v4
        with:
          file: coverage.xml
```

---

## Workflow: Build e Deploy com Docker

```yaml
# .github/workflows/deploy.yml
name: Deploy Produção

on:
  push:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  testes:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      - run: pip install -r requirements.txt pytest
      - run: pytest tests/ -v

  build-e-push:
    needs: testes  # só roda se testes passarem
    runs-on: ubuntu-latest
    
    permissions:
      contents: read
      packages: write
    
    steps:
      - name: 📥 Checkout
        uses: actions/checkout@v4

      - name: 🐳 Login no registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: 🏷️ Extrair metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=sha,prefix=sha-
            type=raw,value=latest,enable={{is_default_branch}}

      - name: 🔨 Build e Push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy:
    needs: build-e-push
    runs-on: ubuntu-latest
    
    steps:
      - name: 🚀 Deploy via SSH
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            cd /app
            docker pull ghcr.io/${{ github.repository }}:latest
            docker-compose up -d --force-recreate
            docker image prune -f
            echo "✅ Deploy concluído!"
```

---

## Secrets — Variáveis Seguras

Nunca coloque senhas/chaves no código. Use GitHub Secrets.

### Configurar no GitHub
```
Repositório → Settings → Secrets and variables → Actions → New repository secret
```

### Usar no workflow
```yaml
steps:
  - name: Deploy
    env:
      OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
      DATABASE_URL: ${{ secrets.DATABASE_URL }}
    run: |
      echo "API Key disponível como variável de ambiente"
      python deploy.py
```

### Secrets comuns para projetos de IA
```
OPENAI_API_KEY        → chave da OpenAI
ANTHROPIC_API_KEY     → chave da Anthropic
DATABASE_URL          → string de conexão do banco
SERVER_HOST           → IP do servidor
SSH_PRIVATE_KEY       → chave SSH para acesso ao servidor
DOCKER_HUB_TOKEN      → token do Docker Hub
```

---

## Workflow: Versionamento Semântico

```yaml
# .github/workflows/release.yml
name: Release

on:
  push:
    tags:
      - 'v*.*.*'  # dispara em tags como v1.2.3

jobs:
  release:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4

      - name: 📝 Criar Release no GitHub
        uses: softprops/action-gh-release@v1
        with:
          body: |
            ## O que mudou nessa versão
            ${{ github.event.head_commit.message }}
          files: |
            dist/*
```

### Como criar uma tag de release
```bash
git tag v1.0.0
git push origin v1.0.0

# Ou com mensagem
git tag -a v1.0.0 -m "Primeira versão estável"
git push origin v1.0.0
```

### Versionamento Semântico (SemVer)
```
v MAJOR . MINOR . PATCH
   │        │       │
   │        │       └── Bug fix, sem breaking change
   │        └────────── Nova funcionalidade, sem breaking change
   └─────────────────── Breaking change (incompatível com versão anterior)

Exemplos:
v1.0.0 → v1.0.1  (corrigiu bug)
v1.0.1 → v1.1.0  (adicionou feature)
v1.1.0 → v2.0.0  (mudou API, quebrou compatibilidade)
```

---

## Workflow: Verificação de Qualidade de Código

```yaml
# .github/workflows/quality.yml
name: Qualidade de Código

on: [push, pull_request]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      
      - name: Instalar ferramentas
        run: pip install ruff black mypy

      - name: 🔍 Ruff (linting)
        run: ruff check app/ --fix

      - name: 🎨 Black (formatação)
        run: black app/ --check

      - name: 🔎 MyPy (tipos)
        run: mypy app/ --ignore-missing-imports
```

---

## Estratégias de Branch

### Gitflow simplificado
```
main          → produção (sempre estável)
  └── develop → desenvolvimento
        ├── feature/nova-funcao
        ├── fix/corrige-bug
        └── feature/outra-coisa
```

### Configurar proteção do branch main
```
Settings → Branches → Add branch protection rule
  ✅ Require a pull request before merging
  ✅ Require status checks to pass (CI deve passar)
  ✅ Require branches to be up to date
```

---

## Rollback — Como Voltar Atrás

### Rollback de tag
```bash
# Ver histórico de deploys
git log --oneline --tags

# Criar tag de rollback apontando para commit anterior
git tag v1.0.1-rollback abc1234  # hash do commit bom
git push origin v1.0.1-rollback
```

### Rollback de Docker
```bash
# No servidor, voltar para imagem anterior
docker pull minha-app:sha-abc1234
docker-compose down
IMAGE=minha-app:sha-abc1234 docker-compose up -d
```

### Workflow de rollback manual
```yaml
# .github/workflows/rollback.yml
name: Rollback Manual

on:
  workflow_dispatch:   # dispara manualmente pela UI do GitHub
    inputs:
      versao:
        description: 'Tag/SHA para fazer rollback'
        required: true

jobs:
  rollback:
    runs-on: ubuntu-latest
    steps:
      - name: 🔄 Rollback
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            cd /app
            docker pull ghcr.io/meu-user/meu-app:${{ inputs.versao }}
            IMAGE=ghcr.io/meu-user/meu-app:${{ inputs.versao }} docker-compose up -d
```

---

## Monitoramento de Workflows

### Notificação no Slack quando deploy falha
```yaml
- name: 📣 Notificar Slack em caso de falha
  if: failure()
  uses: slackapi/slack-github-action@v1
  with:
    webhook: ${{ secrets.SLACK_WEBHOOK }}
    payload: |
      {
        "text": "🚨 Deploy FALHOU no repositório ${{ github.repository }}!\nBranch: ${{ github.ref }}\nCommit: ${{ github.sha }}\nVer: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
      }
```

---

## Checklist: CI/CD

- [ ] Criar primeiro workflow com `on: push` rodando `echo "Hello CI"`
- [ ] Adicionar job de testes automáticos
- [ ] Configurar secrets no GitHub (API Keys, etc.)
- [ ] Criar workflow de build de Docker image
- [ ] Configurar deploy automático no push para main
- [ ] Implementar versionamento com tags semânticas
- [ ] Proteger branch main com required checks
- [ ] Adicionar workflow de rollback manual
- [ ] Entender como fazer rollback rápido em emergências

---

## Recursos

- [GitHub Actions Docs](https://docs.github.com/pt/actions)
- [GitHub Actions Marketplace](https://github.com/marketplace?type=actions) — actions prontas
- [act](https://github.com/nektos/act) — rodar GitHub Actions localmente para testar
- [Semantic Release](https://semantic-release.gitbook.io/) — versionamento automático
