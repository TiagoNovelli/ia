# 🔌 Integração via API — FastAPI & REST

> **Conceito central:** APIs são a cola entre sistemas. Saber criar e consumir APIs permite conectar qualquer serviço, substituir soluções caras e transformar sua IA em um produto real.

---

## O que é uma API REST?

Uma API REST é uma forma padronizada de sistemas se comunicarem via HTTP. Pense como um garçom num restaurante:

- Você (cliente) faz um **pedido** (request)
- O garçom (API) leva para a cozinha
- A cozinha (servidor) processa
- O garçom traz o **resultado** (response)

### Verbos HTTP principais

| Verbo | Uso | Exemplo |
|---|---|---|
| `GET` | Buscar dados | Listar usuários |
| `POST` | Criar / enviar dados | Enviar mensagem para IA |
| `PUT` | Atualizar completamente | Atualizar perfil |
| `PATCH` | Atualizar parcialmente | Mudar só o nome |
| `DELETE` | Deletar | Remover documento |

### Anatomia de uma requisição
```
POST https://api.meusite.com/v1/chat
Headers:
  Content-Type: application/json
  Authorization: Bearer meu-token-aqui

Body:
{
  "mensagem": "Qual é o prazo de entrega?",
  "usuario_id": "123"
}
```

### Anatomia de uma resposta
```
Status: 200 OK
Body:
{
  "resposta": "O prazo de entrega é de 3 a 5 dias úteis.",
  "modelo_usado": "ia_local",
  "tempo_ms": 342
}
```

### Códigos de status importantes
| Código | Significado |
|---|---|
| `200` | Sucesso |
| `201` | Criado com sucesso |
| `400` | Erro do cliente (dados inválidos) |
| `401` | Não autenticado |
| `403` | Sem permissão |
| `404` | Não encontrado |
| `422` | Dados não processáveis (validação falhou) |
| `429` | Muitas requisições (rate limit) |
| `500` | Erro interno do servidor |

---

## FastAPI — O Melhor Framework Python para APIs

### Por que FastAPI?
- ⚡ Muito rápido (assíncrono por padrão)
- 📝 Documentação automática (Swagger)
- ✅ Validação automática com Pydantic
- 🐍 Tipagem Python nativa
- 🔌 Fácil de integrar com modelos de IA

### Instalação
```bash
pip install fastapi uvicorn[standard] pydantic
```

### API mínima funcional
```python
# main.py
from fastapi import FastAPI

app = FastAPI(title="Minha API de IA", version="1.0.0")

@app.get("/")
def health_check():
    return {"status": "ok", "versao": "1.0.0"}

@app.get("/ping")
def ping():
    return {"pong": True}
```

```bash
# Rodar
uvicorn main:app --reload --port 8000

# Documentação automática:
# http://localhost:8000/docs     → Swagger UI
# http://localhost:8000/redoc    → ReDoc
```

---

## Pydantic — Validação de Dados

```python
from pydantic import BaseModel, Field
from typing import Optional
from datetime import datetime

class MensagemRequest(BaseModel):
    mensagem: str = Field(..., min_length=1, max_length=2000, description="Pergunta do usuário")
    usuario_id: Optional[str] = Field(None, description="ID do usuário")
    contexto: Optional[str] = Field(None, description="Contexto adicional")

class MensagemResponse(BaseModel):
    resposta: str
    modelo_usado: str
    tempo_ms: int
    timestamp: datetime = Field(default_factory=datetime.now)

# FastAPI valida automaticamente!
@app.post("/chat", response_model=MensagemResponse)
async def chat(request: MensagemRequest):
    # request.mensagem já foi validada
    # Se vier vazia ou muito grande, FastAPI retorna 422 automaticamente
    ...
```

---

## API Completa de IA

```python
# main.py
import time
from fastapi import FastAPI, HTTPException, Depends, Header
from pydantic import BaseModel, Field
from typing import Optional
import os

app = FastAPI(title="API de IA", version="1.0.0")

# =====================
# Models (Pydantic)
# =====================

class ChatRequest(BaseModel):
    mensagem: str = Field(..., min_length=1, max_length=4000)
    historico: list[dict] = Field(default=[], description="Histórico da conversa")
    modo: str = Field(default="auto", description="auto | local | pago")

class ChatResponse(BaseModel):
    resposta: str
    modelo_usado: str
    tokens_estimados: int
    tempo_ms: int

class DocumentoRequest(BaseModel):
    conteudo: str
    nome: str
    tipo: str = "texto"

# =====================
# Autenticação simples
# =====================

API_KEY = os.getenv("API_KEY", "minha-chave-secreta")

def verificar_api_key(x_api_key: str = Header(...)):
    if x_api_key != API_KEY:
        raise HTTPException(status_code=401, detail="API Key inválida")
    return x_api_key

# =====================
# Endpoints
# =====================

@app.get("/")
def health():
    return {"status": "ok"}

@app.post("/chat", response_model=ChatResponse)
async def chat(
    request: ChatRequest,
    api_key: str = Depends(verificar_api_key)
):
    inicio = time.time()
    
    try:
        # Simula chamada para IA (substitua pela sua lógica)
        resposta = f"Resposta para: {request.mensagem[:50]}..."
        modelo = "ia_local"
        
        tempo_ms = int((time.time() - inicio) * 1000)
        
        return ChatResponse(
            resposta=resposta,
            modelo_usado=modelo,
            tokens_estimados=len(request.mensagem.split()),
            tempo_ms=tempo_ms
        )
    
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

@app.post("/documentos/indexar")
async def indexar_documento(
    doc: DocumentoRequest,
    api_key: str = Depends(verificar_api_key)
):
    # Aqui você indexaria no Chroma/pgvector
    return {"mensagem": f"Documento '{doc.nome}' indexado com sucesso", "id": "doc_123"}

@app.get("/documentos/buscar")
async def buscar_documentos(
    q: str,
    limite: int = 5,
    api_key: str = Depends(verificar_api_key)
):
    # Busca no banco vetorial
    resultados = []  # substituir por busca real
    return {"query": q, "resultados": resultados, "total": len(resultados)}
```

---

## Consumir APIs Externas

### httpx — cliente HTTP moderno (async)
```bash
pip install httpx
```

```python
import httpx
import asyncio

# Síncrono
def chamar_api_sincrona():
    with httpx.Client() as client:
        response = client.post(
            "https://api.openai.com/v1/chat/completions",
            headers={"Authorization": f"Bearer {API_KEY}"},
            json={
                "model": "gpt-3.5-turbo",
                "messages": [{"role": "user", "content": "Olá!"}]
            },
            timeout=30.0
        )
        response.raise_for_status()  # lança erro se status >= 400
        return response.json()

# Assíncrono (preferido em FastAPI)
async def chamar_api_async():
    async with httpx.AsyncClient() as client:
        response = await client.post(
            "https://api.openai.com/v1/chat/completions",
            headers={"Authorization": f"Bearer {API_KEY}"},
            json={
                "model": "gpt-3.5-turbo",
                "messages": [{"role": "user", "content": "Olá!"}]
            },
            timeout=30.0
        )
        response.raise_for_status()
        return response.json()
```

### Tratamento de erros
```python
import httpx
from tenacity import retry, stop_after_attempt, wait_exponential

@retry(
    stop=stop_after_attempt(3),
    wait=wait_exponential(multiplier=1, min=2, max=10)
)
async def chamar_api_com_retry(prompt: str) -> str:
    """Tenta 3 vezes com espera exponencial entre tentativas"""
    async with httpx.AsyncClient() as client:
        try:
            response = await client.post(
                "https://api.openai.com/v1/chat/completions",
                headers={"Authorization": f"Bearer {API_KEY}"},
                json={
                    "model": "gpt-3.5-turbo",
                    "messages": [{"role": "user", "content": prompt}]
                },
                timeout=30.0
            )
            
            if response.status_code == 429:
                raise Exception("Rate limit atingido, aguardando...")
            
            response.raise_for_status()
            return response.json()["choices"][0]["message"]["content"]
        
        except httpx.TimeoutException:
            raise Exception("Timeout na chamada da API")
        except httpx.HTTPStatusError as e:
            raise Exception(f"Erro HTTP {e.response.status_code}")
```

---

## Middlewares e Funcionalidades Avançadas

### CORS (permite frontend acessar a API)
```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000", "https://meusite.com"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

### Rate Limiting
```bash
pip install slowapi
```

```python
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address
from slowapi.errors import RateLimitExceeded

limiter = Limiter(key_func=get_remote_address)
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)

@app.post("/chat")
@limiter.limit("10/minute")  # máximo 10 chamadas por minuto por IP
async def chat(request: Request, body: ChatRequest):
    ...
```

### Logging
```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)
logger = logging.getLogger(__name__)

@app.post("/chat")
async def chat(request: ChatRequest):
    logger.info(f"Nova mensagem recebida: {len(request.mensagem)} chars")
    
    try:
        resposta = processar_mensagem(request.mensagem)
        logger.info(f"Resposta gerada com sucesso")
        return resposta
    except Exception as e:
        logger.error(f"Erro ao processar: {e}")
        raise HTTPException(status_code=500, detail="Erro interno")
```

---

## Variáveis de Ambiente

Nunca coloque chaves de API no código!

```bash
# .env
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=...
DATABASE_URL=postgresql://...
API_KEY=minha-chave-secreta
DEBUG=false
```

```python
# config.py
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    openai_api_key: str
    anthropic_api_key: str = ""
    database_url: str = "sqlite:///./db.sqlite3"
    api_key: str = "dev-key"
    debug: bool = False
    
    class Config:
        env_file = ".env"

settings = Settings()

# Uso em qualquer arquivo
from config import settings
print(settings.openai_api_key)
```

---

## Estrutura de Projeto FastAPI

```
meu-projeto/
├── app/
│   ├── __init__.py
│   ├── main.py          # App FastAPI, rotas principais
│   ├── config.py        # Configurações e variáveis de ambiente
│   ├── models.py        # Pydantic models (request/response)
│   ├── routers/
│   │   ├── chat.py      # Rotas de /chat
│   │   ├── documentos.py # Rotas de /documentos
│   │   └── usuarios.py  # Rotas de /usuarios
│   ├── services/
│   │   ├── ia_service.py    # Lógica de chamada à IA
│   │   ├── rag_service.py   # Lógica de RAG
│   │   └── cache_service.py # Cache de respostas
│   └── database.py      # Conexão com banco
├── tests/
│   └── test_api.py
├── .env
├── requirements.txt
├── Dockerfile
└── docker-compose.yml
```

```python
# app/main.py com routers
from fastapi import FastAPI
from app.routers import chat, documentos

app = FastAPI()

app.include_router(chat.router, prefix="/chat", tags=["Chat"])
app.include_router(documentos.router, prefix="/documentos", tags=["Documentos"])
```

---

## Testando a API

```python
# tests/test_api.py
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_health():
    response = client.get("/")
    assert response.status_code == 200
    assert response.json()["status"] == "ok"

def test_chat():
    response = client.post(
        "/chat",
        headers={"x-api-key": "minha-chave-secreta"},
        json={"mensagem": "Olá!"}
    )
    assert response.status_code == 200
    assert "resposta" in response.json()

def test_chat_sem_auth():
    response = client.post("/chat", json={"mensagem": "Olá!"})
    assert response.status_code == 422  # falta o header
```

```bash
# Rodar testes
pip install pytest
pytest tests/ -v
```

---

## Checklist: APIs com FastAPI

- [ ] Criar API básica com FastAPI rodando localmente
- [ ] Criar modelos Pydantic para request e response
- [ ] Implementar autenticação simples com API Key
- [ ] Adicionar CORS para permitir frontend
- [ ] Consumir API externa com httpx (ex: OpenAI)
- [ ] Implementar retry automático em chamadas externas
- [ ] Adicionar variáveis de ambiente com pydantic-settings
- [ ] Estruturar projeto com routers
- [ ] Escrever ao menos 3 testes básicos
- [ ] Dockerizar a API (ver `06-docker.md`)

---

## Recursos

- [FastAPI Documentação Oficial](https://fastapi.tiangolo.com/)
- [Pydantic Docs](https://docs.pydantic.dev/)
- [httpx Docs](https://www.python-httpx.org/)
- [Tutorial FastAPI completo — TiangolO](https://fastapi.tiangolo.com/tutorial/)
