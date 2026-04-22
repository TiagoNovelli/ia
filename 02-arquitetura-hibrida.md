# 🧩 Arquitetura Híbrida de IA

> **Conceito central:** Combinar IA local (barata, privada) com IA paga (poderosa) e dados próprios (RAG) para criar sistemas eficientes, escaláveis e com custo controlado.

---

## Por que Arquitetura Híbrida?

Usar apenas GPT-4 para tudo é como contratar um neurocirurgião para cortar o cabelo. Funciona, mas é caro demais.

| Cenário | Custo | Quando usar |
|---|---|---|
| Só IA paga (GPT-4) | 🔴 Alto | Nunca como padrão |
| Só IA local (Llama) | 🟡 Baixo | Qualidade pode cair |
| **Híbrido** | 🟢 Ótimo | **Padrão de mercado** |

---

## Diagrama da Arquitetura Híbrida

```
                    Usuário
                       │
                       ▼
              [API Gateway / FastAPI]
                       │
                       ▼
              [Roteador Inteligente]
               /        │         \
              /         │          \
             ▼          ▼           ▼
      [IA Local]   [RAG + Dados]  [IA Paga]
      Llama / Mistral  (Chroma/   (GPT-4 /
      Ollama           pgvector)   Claude)
             \         │          /
              \        │         /
               ▼       ▼        ▼
              [Combina / Pós-processa]
                       │
                       ▼
                  Resposta Final
```

---

## Os 3 Pilares

### Pilar 1: IA Local (Barata)

**O que é:** Modelos rodando na sua própria máquina/servidor, sem custo por token.

**Ferramentas principais:**

#### Ollama — o mais simples para rodar modelos locais
```bash
# Instalação
curl -fsSL https://ollama.ai/install.sh | sh

# Baixar e rodar modelo
ollama pull llama3.2
ollama pull mistral
ollama pull phi3

# Testar
ollama run llama3.2 "O que é machine learning?"
```

#### Usando Ollama via API
```python
import httpx

response = httpx.post(
    "http://localhost:11434/api/generate",
    json={
        "model": "llama3.2",
        "prompt": "Explique RAG em 3 linhas",
        "stream": False
    }
)

print(response.json()["response"])
```

#### Com LangChain
```python
from langchain_community.llms import Ollama

llm = Ollama(model="llama3.2")
resposta = llm.invoke("Classifique se essa pergunta é simples ou complexa: Como fazer bolo?")
print(resposta)
```

**Modelos recomendados por uso:**

| Modelo | Tamanho | Melhor para |
|---|---|---|
| `phi3` | 3.8B | Classificação, tarefas simples |
| `mistral` | 7B | Equilíbrio custo/qualidade |
| `llama3.2` | 3B / 11B | Uso geral |
| `codellama` | 7B/13B | Código |
| `nomic-embed-text` | pequeno | Embeddings locais |

---

### Pilar 2: IA Paga (Fallback / Complexidade)

**Quando usar:** Tarefas que exigem raciocínio complexo, criatividade alta, ou quando a IA local falhou.

```python
import os
from openai import OpenAI
import anthropic

# OpenAI
cliente_openai = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))

# Anthropic (Claude)
cliente_anthropic = anthropic.Anthropic(api_key=os.getenv("ANTHROPIC_API_KEY"))

def chamar_ia_paga(prompt: str, provedor: str = "openai") -> str:
    if provedor == "openai":
        response = cliente_openai.chat.completions.create(
            model="gpt-4o-mini",  # mais barato que gpt-4
            messages=[{"role": "user", "content": prompt}]
        )
        return response.choices[0].message.content
    
    elif provedor == "anthropic":
        response = cliente_anthropic.messages.create(
            model="claude-3-haiku-20240307",  # mais barato
            max_tokens=1024,
            messages=[{"role": "user", "content": prompt}]
        )
        return response.content[0].text
```

**Hierarquia de custo (menor → maior):**
```
phi3 local → mistral local → gpt-4o-mini → claude-haiku → gpt-4o → claude-sonnet → claude-opus
```

---

### Pilar 3: RAG (Seus Próprios Dados)

> Detalhado no arquivo `03-rag-dados.md`. Aqui o contexto de como encaixa na arquitetura.

RAG é a camada que faz a IA "saber" sobre sua empresa, seus documentos, seu produto — sem precisar treinar o modelo.

```
Pergunta sobre produto X
         ↓
[Busca nos documentos da empresa]
         ↓
"Encontrei: o produto X custa R$50 e tem garantia de 1 ano"
         ↓
[Injeta no prompt da IA local]
         ↓
Resposta precisa e contextualizada
```

---

## O Roteador — Cérebro da Arquitetura

O roteador decide qual componente usar. Pode ser simples (if/else) ou inteligente (outro modelo decide).

### Roteador simples (baseado em regras)
```python
def rotear(pergunta: str, contexto_encontrado: bool) -> str:
    """
    Retorna qual modelo usar baseado em heurísticas
    """
    pergunta_lower = pergunta.lower()
    
    # Tarefas que precisam de IA paga
    tarefas_complexas = [
        "analise juridica", "contrato", "diagnóstico",
        "estratégia", "código complexo", "tradução técnica"
    ]
    
    # Tarefas que a IA local resolve bem
    tarefas_simples = [
        "classifica", "resume", "extrai", "formata",
        "lista", "categoriza"
    ]
    
    if any(t in pergunta_lower for t in tarefas_complexas):
        return "ia_paga"
    
    if contexto_encontrado and any(t in pergunta_lower for t in tarefas_simples):
        return "ia_local_com_rag"
    
    if contexto_encontrado:
        return "ia_local_com_rag"
    
    return "ia_paga"  # fallback padrão
```

### Roteador inteligente (IA decide)
```python
from langchain_community.llms import Ollama

classificador = Ollama(model="phi3")  # modelo pequeno e rápido

def rotear_inteligente(pergunta: str) -> str:
    prompt = f"""
    Classifique a pergunta abaixo em uma categoria. 
    Responda APENAS com uma palavra: SIMPLES, MEDIA ou COMPLEXA
    
    Pergunta: {pergunta}
    
    Categoria:"""
    
    categoria = classificador.invoke(prompt).strip().upper()
    
    mapa = {
        "SIMPLES": "ia_local",
        "MEDIA": "ia_local_com_rag", 
        "COMPLEXA": "ia_paga"
    }
    
    return mapa.get(categoria, "ia_paga")
```

---

## Sistema Completo — Exemplo Funcional

```python
import httpx
from langchain_community.llms import Ollama
from langchain_community.vectorstores import Chroma
from langchain_openai import OpenAIEmbeddings, ChatOpenAI
from langchain.schema.output_parser import StrOutputParser

class SistemaHibrido:
    def __init__(self):
        # IA Local
        self.ia_local = Ollama(model="mistral")
        
        # IA Paga (só quando necessário)
        self.ia_paga = ChatOpenAI(model="gpt-4o-mini")
        
        # Banco vetorial (RAG)
        self.vectorstore = Chroma(
            persist_directory="./db",
            embedding_function=OpenAIEmbeddings()  # ou embeddings locais
        )
        self.retriever = self.vectorstore.as_retriever(search_kwargs={"k": 3})
    
    def buscar_contexto(self, pergunta: str) -> str:
        docs = self.retriever.invoke(pergunta)
        if not docs:
            return ""
        return "\n\n".join([doc.page_content for doc in docs])
    
    def responder(self, pergunta: str) -> dict:
        # 1. Busca contexto
        contexto = self.buscar_contexto(pergunta)
        
        # 2. Decide qual modelo usar
        if contexto:
            # Tem dados relevantes → usa IA local com contexto
            prompt = f"""
            Contexto disponível:
            {contexto}
            
            Pergunta: {pergunta}
            
            Responda baseado no contexto acima:
            """
            resposta = self.ia_local.invoke(prompt)
            modelo_usado = "ia_local_com_rag"
        
        elif len(pergunta.split()) < 10:
            # Pergunta curta/simples → IA local direta
            resposta = self.ia_local.invoke(pergunta)
            modelo_usado = "ia_local_direta"
        
        else:
            # Complexo e sem contexto → IA paga
            resposta = (self.ia_paga | StrOutputParser()).invoke(pergunta)
            modelo_usado = "ia_paga"
        
        return {
            "resposta": resposta,
            "modelo_usado": modelo_usado,
            "contexto_encontrado": bool(contexto)
        }

# Uso
sistema = SistemaHibrido()
resultado = sistema.responder("Qual é a política de devolução do produto?")
print(f"Resposta: {resultado['resposta']}")
print(f"Modelo: {resultado['modelo_usado']}")
```

---

## Estratégias de Redução de Custo

### 1. Cache de respostas
```python
import hashlib
import json
from functools import lru_cache

cache = {}

def resposta_cacheada(pergunta: str) -> str | None:
    chave = hashlib.md5(pergunta.encode()).hexdigest()
    return cache.get(chave)

def salvar_cache(pergunta: str, resposta: str):
    chave = hashlib.md5(pergunta.encode()).hexdigest()
    cache[chave] = resposta

# Perguntas idênticas não chamam API
resposta = resposta_cacheada(pergunta)
if not resposta:
    resposta = chamar_ia(pergunta)
    salvar_cache(pergunta, resposta)
```

### 2. Compressão de prompt
```python
def comprimir_contexto(documentos: list, max_tokens: int = 500) -> str:
    """Reduz o contexto para caber no limite de tokens"""
    texto_completo = "\n".join([doc.page_content for doc in documentos])
    
    # Simplificação: corta pelo tamanho
    palavras = texto_completo.split()
    if len(palavras) > max_tokens:
        return " ".join(palavras[:max_tokens]) + "..."
    
    return texto_completo
```

### 3. Modelo escalonado
```python
HIERARQUIA_MODELOS = [
    ("phi3",         "ia_local",   0.00),      # R$0 por token
    ("mistral",      "ia_local",   0.00),      # R$0 por token
    ("gpt-4o-mini",  "ia_paga",    0.000150),  # por 1k tokens
    ("gpt-4o",       "ia_paga",    0.002500),  # por 1k tokens
]

def escolher_modelo_por_orcamento(budget_por_chamada: float):
    for modelo, tipo, custo in HIERARQUIA_MODELOS:
        if custo <= budget_por_chamada:
            return modelo, tipo
    return HIERARQUIA_MODELOS[0]  # fallback para local
```

---

## Checklist: Arquitetura Híbrida

- [ ] Instalar e testar Ollama com pelo menos 2 modelos
- [ ] Entender a diferença de qualidade entre modelos locais e pagos
- [ ] Implementar um roteador simples baseado em regras
- [ ] Criar um sistema com fallback automático (local → pago)
- [ ] Implementar cache básico de respostas
- [ ] Medir custo por chamada e otimizar
- [ ] Integrar RAG na camada local

---

## Recursos

- [Ollama](https://ollama.ai/) — rodar modelos localmente
- [OpenRouter](https://openrouter.ai/) — API unificada para vários modelos
- [LiteLLM](https://litellm.ai/) — biblioteca Python para chamar qualquer modelo com a mesma interface
- [Hugging Face Models](https://huggingface.co/models) — catálogo de modelos open-source
