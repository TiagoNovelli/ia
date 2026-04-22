# 🔥 Orquestração de IA

> **Conceito central:** Orquestração é a arte de coordenar múltiplos componentes de IA (modelos, ferramentas, dados, APIs) para resolver um problema maior de forma eficiente e controlada.

---

## O que é Orquestração?

Imagine uma cozinha de restaurante: o chef não faz tudo sozinho. Ele coordena a equipe — quem corta, quem cozinha, quem monta o prato. Orquestração de IA é o mesmo: **você decide quem faz o quê, quando, e em qual ordem.**

Sem orquestração, você tem:
- Uma IA respondendo tudo (caro e impreciso)

Com orquestração, você tem:
- Etapa 1 → modelo barato classifica o problema
- Etapa 2 → busca em base de dados (RAG)
- Etapa 3 → modelo avançado gera a resposta final
- Etapa 4 → validação automática do resultado

---

## Por que é o Tema Mais Importante?

| Sem Orquestração | Com Orquestração |
|---|---|
| Usa GPT-4 para tudo | Usa modelo certo para cada tarefa |
| Custo alto | Custo controlado |
| Sistema rígido | Sistema adaptável |
| Difícil de escalar | Escala naturalmente |

---

## Conceitos Fundamentais

### 1. Chain (Cadeia)
Sequência de etapas executadas em ordem.

```
Input → [Etapa A] → [Etapa B] → [Etapa C] → Output
```

**Exemplo prático:**
```
Pergunta do usuário
       ↓
[Traduz para inglês]
       ↓
[Busca contexto no banco vetorial]
       ↓
[Gera resposta com contexto]
       ↓
[Traduz resposta de volta]
       ↓
Resposta final
```

### 2. Router (Roteador)
Decide qual caminho seguir com base no input.

```
Input
  │
  ├── É uma pergunta simples? → Modelo barato
  ├── Precisa de dados?       → RAG + Modelo médio
  └── É complexo/criativo?    → Modelo avançado
```

### 3. Parallel (Paralelismo)
Executa múltiplas etapas ao mesmo tempo.

```
Input
  ├──→ [Busca no banco A] ──┐
  ├──→ [Busca no banco B] ──┼──→ [Combina resultados] → Output
  └──→ [Busca na web]    ──┘
```

### 4. Loop (Laço)
Repete até atingir uma condição.

```
Input → [Agente tenta resolver]
              ↓
        Resolveu? ──Sim──→ Output
              │
             Não
              ↓
        [Tenta de novo com nova estratégia]
```

---

## LangChain — Framework de Orquestração

### O que é
LangChain é o framework mais popular para construir pipelines com LLMs. Ele abstrai a complexidade de conectar modelos, memória, ferramentas e dados.

### Instalação
```bash
pip install langchain langchain-openai langchain-community
```

### Conceitos do LangChain

#### Prompt Template
```python
from langchain.prompts import PromptTemplate

template = PromptTemplate(
    input_variables=["contexto", "pergunta"],
    template="""
    Use o contexto abaixo para responder a pergunta.
    
    Contexto: {contexto}
    
    Pergunta: {pergunta}
    
    Resposta:
    """
)

prompt_formatado = template.format(
    contexto="Python é uma linguagem de programação criada em 1991.",
    pergunta="Quando Python foi criado?"
)
```

#### Chain básica
```python
from langchain_openai import ChatOpenAI
from langchain.prompts import ChatPromptTemplate
from langchain.schema.output_parser import StrOutputParser

# Modelo
model = ChatOpenAI(model="gpt-3.5-turbo", temperature=0)

# Prompt
prompt = ChatPromptTemplate.from_template(
    "Responda em português: {pergunta}"
)

# Chain: prompt → model → parser
chain = prompt | model | StrOutputParser()

# Executar
resposta = chain.invoke({"pergunta": "O que é machine learning?"})
print(resposta)
```

#### Chain com RAG
```python
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from langchain_community.vectorstores import Chroma
from langchain.prompts import ChatPromptTemplate
from langchain.schema.runnable import RunnablePassthrough
from langchain.schema.output_parser import StrOutputParser

# Retriever (busca no banco vetorial)
embeddings = OpenAIEmbeddings()
vectorstore = Chroma(persist_directory="./db", embedding_function=embeddings)
retriever = vectorstore.as_retriever(search_kwargs={"k": 3})

# Prompt com contexto
prompt = ChatPromptTemplate.from_template("""
Responda a pergunta baseado apenas no contexto abaixo:

Contexto:
{contexto}

Pergunta: {pergunta}
""")

model = ChatOpenAI(model="gpt-3.5-turbo")

# Chain completa com RAG
chain = (
    {"contexto": retriever, "pergunta": RunnablePassthrough()}
    | prompt
    | model
    | StrOutputParser()
)

resposta = chain.invoke("O que diz o manual sobre segurança?")
```

#### Router — Decidindo qual modelo usar
```python
from langchain.prompts import PromptTemplate
from langchain_openai import ChatOpenAI

modelo_barato = ChatOpenAI(model="gpt-3.5-turbo")
modelo_caro   = ChatOpenAI(model="gpt-4")

def rotear_pergunta(pergunta: str):
    """Decide qual modelo usar baseado na complexidade"""
    palavras_complexas = ["analise", "compare", "explique detalhadamente", "code", "código"]
    
    eh_complexo = any(p in pergunta.lower() for p in palavras_complexas)
    
    if eh_complexo:
        print("→ Usando GPT-4 (complexo)")
        return modelo_caro
    else:
        print("→ Usando GPT-3.5 (simples)")
        return modelo_barato

pergunta = "Me explique detalhadamente como funciona o transformer"
modelo = rotear_pergunta(pergunta)
resposta = modelo.invoke(pergunta)
```

---

## n8n — Orquestração Visual

### O que é
n8n é uma ferramenta de automação de fluxos **visual** (drag-and-drop) que conecta dezenas de serviços e APIs, incluindo OpenAI, Google, bancos de dados, etc.

### Quando usar n8n vs LangChain

| n8n | LangChain |
|---|---|
| Fluxos visuais | Código Python |
| Menos flexível | Mais flexível |
| Setup rápido | Curva de aprendizado maior |
| Bom para automações | Bom para sistemas complexos |
| Ideal para não-devs | Ideal para devs |

### Instalação com Docker
```bash
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```

Acesse: `http://localhost:5678`

### Exemplo de fluxo n8n (conceitual)
```
[Webhook] → recebe mensagem do usuário
    ↓
[OpenAI Node] → classifica intenção
    ↓
[Switch] → roteia por intenção
    ├── "suporte" → [Busca no Notion] → [OpenAI] → responde
    ├── "vendas"  → [CRM Node] → responde
    └── "outro"   → [Email Node] → encaminha para humano
```

---

## Padrões de Orquestração para Memorizar

### Padrão 1: Sequential Chain
```
A → B → C → D
```
Cada saída alimenta a próxima entrada. Simples e previsível.

### Padrão 2: Map-Reduce
```
Lista de itens
    │
    ├→ [Processa item 1]  ─┐
    ├→ [Processa item 2]  ─┼→ [Combina/Resume tudo]
    └→ [Processa item N]  ─┘
```
Útil para processar documentos grandes em pedaços.

### Padrão 3: Reflexion (Auto-crítica)
```
[Gera resposta] → [Critica a resposta] → [Melhora a resposta]
                         ↑___________________________|
```
O modelo avalia sua própria saída e itera.

### Padrão 4: Ensemble
```
Mesmo input →  [Modelo A] ─┐
               [Modelo B] ─┼→ [Votação/Combinação] → Output
               [Modelo C] ─┘
```
Múltiplos modelos, melhor resultado.

---

## Controlando Custo na Orquestração

### Estratégia de fallback
```python
async def chamar_com_fallback(prompt: str) -> str:
    try:
        # Tenta modelo barato primeiro
        resposta = await modelo_barato.ainvoke(prompt)
        if qualidade_ok(resposta):
            return resposta
    except Exception:
        pass
    
    # Fallback para modelo caro
    return await modelo_caro.ainvoke(prompt)
```

### Cache de respostas
```python
from langchain.cache import InMemoryCache
from langchain.globals import set_llm_cache

# Perguntas idênticas não chamam a API novamente
set_llm_cache(InMemoryCache())
```

### Contagem de tokens antes de chamar
```python
import tiktoken

def contar_tokens(texto: str, modelo: str = "gpt-3.5-turbo") -> int:
    enc = tiktoken.encoding_for_model(modelo)
    return len(enc.encode(texto))

tokens = contar_tokens(meu_prompt)
print(f"Tokens: {tokens} | Custo estimado: ${tokens * 0.000002:.6f}")
```

---

## Checklist: O que Saber em Orquestração

- [ ] Entender o que é uma chain e como montar uma
- [ ] Saber rotear perguntas para modelos diferentes
- [ ] Conectar RAG com orquestração (chain com retriever)
- [ ] Implementar fallback entre modelos
- [ ] Usar cache para reduzir custo
- [ ] Montar um pipeline sequencial completo com LangChain
- [ ] Entender quando usar n8n vs código

---

## Recursos para Aprofundar

- [Documentação LangChain](https://python.langchain.com/docs/get_started/introduction)
- [n8n Docs](https://docs.n8n.io/)
- [LangChain Cookbook (exemplos práticos)](https://github.com/langchain-ai/langchain/tree/master/cookbook)
- Curso: LangChain for LLM Application Development (DeepLearning.AI — gratuito)
