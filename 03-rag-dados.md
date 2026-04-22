# 📚 RAG — Retrieval-Augmented Generation

> **Conceito central:** Em vez de treinar um modelo com seus dados (caro e lento), você ensina o modelo a **buscar** informação relevante em tempo real antes de responder. É como dar um Google personalizado para a IA.

---

## O Problema que RAG Resolve

**Sem RAG:**
```
Usuário: "Qual é o prazo de entrega para o produto X?"
IA: "Desculpe, não tenho essa informação." ❌
```

**Com RAG:**
```
Usuário: "Qual é o prazo de entrega para o produto X?"
Sistema: [Busca nos documentos da empresa]
Sistema: [Encontra: "Produto X: entrega em 3-5 dias úteis"]
IA: "O prazo de entrega para o Produto X é de 3 a 5 dias úteis." ✅
```

---

## Como RAG Funciona — Passo a Passo

### Fase 1: Indexação (feita uma vez)
```
Seus documentos (PDFs, TXTs, planilhas...)
              ↓
         [Chunking]
    divide em pedaços menores
              ↓
        [Embedding]
   converte texto em números (vetores)
              ↓
      [Banco Vetorial]
    armazena vetores + texto original
```

### Fase 2: Consulta (feita a cada pergunta)
```
Pergunta do usuário
         ↓
    [Embedding]
converte a pergunta em vetor
         ↓
  [Busca por Similaridade]
  encontra vetores parecidos
         ↓
 [Recupera textos relevantes]
         ↓
[Monta prompt: contexto + pergunta]
         ↓
      [LLM responde]
         ↓
   Resposta com base nos dados
```

---

## Conceito de Embedding

Um embedding converte texto em uma lista de números (vetor) que captura o **significado semântico**.

```
"cachorro"  → [0.2, 0.8, 0.1, 0.9, ...]
"cão"       → [0.21, 0.79, 0.11, 0.88, ...]  ← muito próximo!
"automóvel" → [0.9, 0.1, 0.7, 0.2, ...]       ← muito diferente
```

**Textos com significado parecido ficam próximos no espaço vetorial.** É isso que permite a busca por similaridade.

---

## Chunking — Dividindo Documentos

Antes de criar embeddings, você precisa dividir o documento em pedaços (chunks).

### Por que dividir?
- Modelos têm limite de tokens
- Busca mais precisa em pedaços menores
- Contexto relevante fica isolado

### Estratégias de Chunking

```python
from langchain.text_splitter import (
    RecursiveCharacterTextSplitter,
    CharacterTextSplitter,
    MarkdownHeaderTextSplitter
)

# Estratégia 1: Por tamanho com sobreposição (mais comum)
splitter = RecursiveCharacterTextSplitter(
    chunk_size=500,      # máximo de caracteres por chunk
    chunk_overlap=50,    # sobreposição entre chunks (mantém contexto)
    separators=["\n\n", "\n", ".", " "]  # tenta quebrar nesses pontos
)

chunks = splitter.split_text(texto_grande)
print(f"Gerou {len(chunks)} chunks")
print(f"Primeiro chunk:\n{chunks[0]}")
```

```python
# Estratégia 2: Por headers de Markdown (para documentação)
splitter_md = MarkdownHeaderTextSplitter(
    headers_to_split_on=[
        ("#", "titulo"),
        ("##", "secao"),
        ("###", "subsecao"),
    ]
)

chunks_md = splitter_md.split_text(texto_markdown)
```

**Regra geral para tamanho de chunk:**
| Tipo de documento | chunk_size | chunk_overlap |
|---|---|---|
| FAQs, QnA | 200–300 | 20 |
| Artigos, blog posts | 500–800 | 50–100 |
| Manuais técnicos | 800–1200 | 100–200 |
| Código | 300–500 | 30 |

---

## Chroma — Banco Vetorial para Desenvolvimento

### Instalação
```bash
pip install chromadb langchain-community
```

### Criando e populando o banco
```python
from langchain_community.vectorstores import Chroma
from langchain_openai import OpenAIEmbeddings
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_community.document_loaders import (
    PyPDFLoader,
    TextLoader,
    DirectoryLoader
)

# 1. Carregar documentos
loader = DirectoryLoader("./documentos", glob="**/*.pdf", loader_cls=PyPDFLoader)
documentos = loader.load()
print(f"Carregados {len(documentos)} documentos")

# 2. Dividir em chunks
splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=50)
chunks = splitter.split_documents(documentos)
print(f"Gerados {len(chunks)} chunks")

# 3. Criar embeddings e salvar no banco
embeddings = OpenAIEmbeddings()  # ou usar embeddings locais

vectorstore = Chroma.from_documents(
    documents=chunks,
    embedding=embeddings,
    persist_directory="./chroma_db"  # salva no disco
)

print("Banco vetorial criado com sucesso!")
```

### Usando embeddings locais (sem custo)
```bash
ollama pull nomic-embed-text
```

```python
from langchain_community.embeddings import OllamaEmbeddings

# Embeddings locais — sem custo por token
embeddings = OllamaEmbeddings(model="nomic-embed-text")

vectorstore = Chroma.from_documents(
    documents=chunks,
    embedding=embeddings,
    persist_directory="./chroma_db"
)
```

### Buscando no banco
```python
# Carrega banco existente
vectorstore = Chroma(
    persist_directory="./chroma_db",
    embedding_function=embeddings
)

# Busca simples
docs = vectorstore.similarity_search("prazo de entrega", k=3)
for doc in docs:
    print(f"Score relevância:")
    print(doc.page_content[:200])
    print("---")

# Busca com score de similaridade
docs_com_score = vectorstore.similarity_search_with_score("garantia do produto", k=3)
for doc, score in docs_com_score:
    print(f"Score: {score:.3f} | {doc.page_content[:100]}")
```

---

## PostgreSQL + pgvector — Para Produção

### Por que usar PostgreSQL em vez de Chroma?
- Chroma: ótimo para protótipos e desenvolvimento
- pgvector: produção, escalabilidade, já integra com seu banco de dados

### Setup com Docker
```yaml
# docker-compose.yml
services:
  postgres:
    image: pgvector/pgvector:pg16
    environment:
      POSTGRES_DB: ragdb
      POSTGRES_USER: user
      POSTGRES_PASSWORD: senha
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

```bash
docker-compose up -d
```

### Configurar banco
```sql
-- Habilitar extensão vetorial
CREATE EXTENSION IF NOT EXISTS vector;

-- Criar tabela para documentos
CREATE TABLE documentos (
    id BIGSERIAL PRIMARY KEY,
    conteudo TEXT,
    embedding VECTOR(1536),  -- 1536 = dimensão do OpenAI
    metadata JSONB,
    criado_em TIMESTAMP DEFAULT NOW()
);

-- Índice para busca eficiente
CREATE INDEX ON documentos USING ivfflat (embedding vector_cosine_ops)
    WITH (lists = 100);
```

### Usando com LangChain
```python
from langchain_community.vectorstores import PGVector

CONNECTION_STRING = "postgresql+psycopg2://user:senha@localhost:5432/ragdb"

vectorstore = PGVector.from_documents(
    documents=chunks,
    embedding=embeddings,
    connection_string=CONNECTION_STRING,
    collection_name="documentos_empresa"
)
```

---

## Pipeline RAG Completo

```python
from langchain_community.vectorstores import Chroma
from langchain_community.embeddings import OllamaEmbeddings
from langchain_community.llms import Ollama
from langchain.prompts import ChatPromptTemplate
from langchain.schema.runnable import RunnablePassthrough
from langchain.schema.output_parser import StrOutputParser

# Setup
embeddings = OllamaEmbeddings(model="nomic-embed-text")
vectorstore = Chroma(persist_directory="./chroma_db", embedding_function=embeddings)
retriever = vectorstore.as_retriever(
    search_type="similarity",
    search_kwargs={"k": 4}
)

llm = Ollama(model="mistral")

# Prompt template para RAG
prompt = ChatPromptTemplate.from_template("""
Você é um assistente prestativo. Responda a pergunta usando APENAS as informações do contexto abaixo.
Se a resposta não estiver no contexto, diga "Não encontrei essa informação nos documentos disponíveis."

Contexto:
{contexto}

Pergunta: {pergunta}

Resposta:
""")

def formatar_docs(docs):
    return "\n\n".join([f"[Trecho {i+1}]:\n{doc.page_content}" for i, doc in enumerate(docs)])

# Chain RAG completa
chain_rag = (
    {
        "contexto": retriever | formatar_docs,
        "pergunta": RunnablePassthrough()
    }
    | prompt
    | llm
    | StrOutputParser()
)

# Uso
resposta = chain_rag.invoke("Qual é a política de devolução?")
print(resposta)
```

---

## Carregadores de Documentos

```python
from langchain_community.document_loaders import (
    PyPDFLoader,           # PDFs
    TextLoader,            # .txt
    CSVLoader,             # .csv
    UnstructuredWordDocumentLoader,  # .docx
    WebBaseLoader,         # páginas web
    JSONLoader,            # .json
    NotionDirectoryLoader, # Notion exports
)

# PDF
loader = PyPDFLoader("manual.pdf")
docs = loader.load()

# Site web
loader = WebBaseLoader("https://meusite.com/faq")
docs = loader.load()

# CSV
loader = CSVLoader("produtos.csv", source_column="descricao")
docs = loader.load()

# Múltiplos arquivos de uma pasta
from langchain_community.document_loaders import DirectoryLoader
loader = DirectoryLoader("./docs", glob="**/*.pdf", loader_cls=PyPDFLoader)
docs = loader.load()
```

---

## Métricas de Qualidade do RAG

### Verificar se a busca está funcionando
```python
def avaliar_recuperacao(perguntas_teste: list, respostas_esperadas: list):
    """Testa se o RAG está recuperando os documentos certos"""
    
    acertos = 0
    for pergunta, resposta_esperada in zip(perguntas_teste, respostas_esperadas):
        docs = retriever.invoke(pergunta)
        contexto = " ".join([doc.page_content for doc in docs])
        
        # Verifica se a resposta esperada está no contexto recuperado
        if any(termo in contexto.lower() for termo in resposta_esperada.lower().split()):
            acertos += 1
    
    taxa_acerto = acertos / len(perguntas_teste) * 100
    print(f"Taxa de acerto na recuperação: {taxa_acerto:.1f}%")
    return taxa_acerto

# Teste
perguntas = ["prazo de entrega", "como devolver produto", "formas de pagamento"]
respostas_esperadas = ["3-5 dias úteis", "30 dias", "pix cartão boleto"]

avaliar_recuperacao(perguntas, respostas_esperadas)
```

---

## RAG vs Fine-tuning — Quando usar cada um

| Critério | RAG | Fine-tuning |
|---|---|---|
| **Custo** | Baixo | Alto |
| **Tempo para implementar** | Horas | Dias/semanas |
| **Dados precisam ser atualizados?** | Sim → RAG | Não → Fine-tuning |
| **Volume de dados** | Qualquer | Precisa de muitos exemplos |
| **Privacidade dos dados** | Dados ficam no seu banco | Dados vão para treinamento |
| **Quando usar** | 90% dos casos | Comportamento/estilo específico |

> 💡 **Regra geral:** Comece sempre com RAG. Fine-tuning só quando RAG não resolver.

---

## Checklist: RAG

- [ ] Entender o que é embedding e similaridade semântica
- [ ] Implementar chunking de documentos com sobreposição
- [ ] Criar banco vetorial com Chroma
- [ ] Indexar PDFs e arquivos de texto
- [ ] Implementar busca por similaridade
- [ ] Montar chain RAG completa com LangChain
- [ ] Usar embeddings locais (nomic-embed-text via Ollama)
- [ ] Avaliar qualidade da recuperação com perguntas de teste
- [ ] Migrar para pgvector quando ir para produção

---

## Recursos

- [LangChain: RAG Tutorial](https://python.langchain.com/docs/tutorials/rag/)
- [Chroma Docs](https://docs.trychroma.com/)
- [pgvector GitHub](https://github.com/pgvector/pgvector)
- [Nomic Embed Text (embeddings locais)](https://ollama.com/library/nomic-embed-text)
- Curso: Building and Evaluating Advanced RAG — DeepLearning.AI (gratuito)
