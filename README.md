# 🧠 Estudos — IA & Engenharia de Software

Repositório de material de estudo focado nos **fundamentos que não mudam** em sistemas de IA e engenharia de software moderna.

> **Mentalidade:** *"Como eu resolvo isso com o menor custo possível?"*  
> Ferramentas mudam todo mês. Arquitetura e princípios, não.

---

## 📚 Conteúdo

| # | Tema | Prioridade | Arquivo |
|---|---|---|---|
| 01 | Orquestração de IA (LangChain, n8n) | 🔥 Alta | [01-orquestracao-ia.md](./01-orquestracao-ia.md) |
| 02 | Arquitetura Híbrida (local + pago + RAG) | 🔥 Alta | [02-arquitetura-hibrida.md](./02-arquitetura-hibrida.md) |
| 03 | RAG — Retrieval-Augmented Generation | 🔥 Alta | [03-rag-dados.md](./03-rag-dados.md) |
| 04 | APIs com FastAPI e REST | 🔥 Alta | [04-apis-fastapi.md](./04-apis-fastapi.md) |
| 05 | CI/CD com GitHub Actions | 🟡 Alta | [05-cicd-github-actions.md](./05-cicd-github-actions.md) |
| 06 | Docker — Containerização | 🔥 Alta | [06-docker.md](./06-docker.md) |
| 07 | Agentes de IA | 🟡 Alta | [07-agentes-ia.md](./07-agentes-ia.md) |
| 08 | Data Engineering (Airflow, Spark) | ⚪ Baixa inicial | [08-data-engineering.md](./08-data-engineering.md) |

---

## 🗺️ Roadmap Sugerido (8 semanas)

```
Semana 1-2: Docker + FastAPI
  → Dockerizar uma API Python simples
  → Criar endpoint /chat que chama um LLM

Semana 3-4: RAG + Banco Vetorial
  → Indexar seus próprios documentos com Chroma
  → Criar chat que responde com base nos seus dados

Semana 5-6: Orquestração + Arquitetura Híbrida
  → Implementar roteador (IA local vs paga)
  → Montar pipeline completo com LangChain

Semana 7-8: CI/CD + Deploy
  → GitHub Actions para testes automáticos
  → Deploy automático com Docker no servidor
```

---

## 🏗️ O Stack do Mercado

```
                    Usuário
                       │
              [FastAPI — API Layer]
                       │
              [Roteador Inteligente]
             /          │          \
            /           │           \
    [Ollama]     [Chroma/pgvector]  [OpenAI/Claude]
    IA Local          RAG             IA Paga
            \           │           /
             \          │          /
              [Resposta Final]
                       │
                  [GitHub Actions]
                  CI/CD automático
                       │
              [Docker + Produção]
```

---

## ⚠️ O que NÃO fazer

- ❌ Usar GPT-4 para tudo (caro)
- ❌ Fine-tuning antes de tentar RAG
- ❌ Correr atrás de frameworks novos antes de dominar os fundamentos
- ❌ Deploy manual (sempre automatize)
- ❌ Colocar API Keys no código

---

## 🎯 Se dominar isso, você está à frente de 90%

1. **Orquestração** → quebrar problemas, controlar fluxo
2. **APIs** → FastAPI, REST, JSON
3. **RAG** → Chroma ou pgvector + embeddings
4. **Docker** → containerizar tudo
5. **Arquitetura** → IA local + IA paga + dados próprios

---

*Última atualização: Abril 2026*
