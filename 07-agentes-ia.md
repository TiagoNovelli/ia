# 🤖 Agentes de IA — Conceito e Implementação

> **Conceito central:** Um agente de IA é um sistema que percebe o ambiente, raciocina sobre o que fazer e toma ações de forma autônoma para atingir um objetivo — repetindo esse ciclo até concluir a tarefa.

---

## O que é um Agente?

Um chatbot responde uma pergunta e para.
Um agente **decide o que fazer a seguir** para atingir um objetivo.

```
Chatbot:
Usuário: "Pesquise sobre IA no Brasil e me mande um resumo por email"
Bot: "Claro! Aqui está um resumo sobre IA no Brasil: [inventou dados] ❌"

Agente:
Usuário: "Pesquise sobre IA no Brasil e me mande um resumo por email"
Agente: [usa ferramenta de busca na web] ← AÇÃO REAL
Agente: [lê os resultados]
Agente: [compila resumo com dados reais]
Agente: [usa ferramenta de email] ← AÇÃO REAL
Agente: "Email enviado com o resumo! ✅"
```

---

## Os 4 Pilares de um Agente

### 1. 🧰 Tools (Ferramentas)
O que o agente pode **fazer**. São funções que o agente pode chamar.

```python
# Exemplos de tools:
- buscar_na_web(query)
- ler_arquivo(caminho)
- escrever_arquivo(caminho, conteudo)
- executar_python(codigo)
- enviar_email(para, assunto, corpo)
- buscar_no_banco(sql)
- chamar_api(url, dados)
```

### 2. 🧠 Memory (Memória)
O que o agente **lembra**.

```
Memória de Curto Prazo → Contexto da conversa atual (janela do prompt)
Memória de Longo Prazo → Banco vetorial com histórico persistente
Memória de Trabalho   → Estado interno durante execução (variáveis)
```

### 3. 📋 Planning (Planejamento)
Como o agente **decide** o que fazer. O modelo raciocina sobre os passos necessários.

```
Objetivo: "Criar um relatório de vendas do mês passado"

Plano do agente:
1. Buscar dados de vendas no banco
2. Calcular totais e médias
3. Identificar produto mais vendido
4. Comparar com mês anterior
5. Criar arquivo de relatório
6. Enviar por email para o gestor
```

### 4. 🔁 Loops (Ciclos de execução)
O agente **itera** até completar o objetivo.

```
Percebe → Raciocina → Age → Observa → [repete até terminar]
```

---

## O Ciclo ReAct (Reasoning + Acting)

O padrão mais usado em agentes modernos:

```
[THOUGHT]  → "Preciso saber o clima em São Paulo"
[ACTION]   → buscar_clima(cidade="São Paulo")
[OBSERVATION] → "Temperatura: 28°C, ensolarado"

[THOUGHT]  → "Agora preciso saber a previsão para amanhã"
[ACTION]   → buscar_previsao(cidade="São Paulo", dias=1)
[OBSERVATION] → "Amanhã: 25°C, chuva à tarde"

[THOUGHT]  → "Tenho todas as informações necessárias"
[FINAL ANSWER] → "Em São Paulo hoje está 28°C e ensolarado. Amanhã terá chuva à tarde."
```

---

## Implementando Agentes com LangChain

### Agente com ferramentas simples
```python
from langchain_openai import ChatOpenAI
from langchain.agents import create_react_agent, AgentExecutor
from langchain.tools import tool
from langchain import hub

# === 1. Definir ferramentas ===

@tool
def calcular(expressao: str) -> str:
    """Calcula expressões matemáticas. Ex: '2 + 2', '10 * 5 / 2'"""
    try:
        resultado = eval(expressao)  # em produção, use uma lib segura
        return str(resultado)
    except Exception as e:
        return f"Erro: {e}"

@tool
def buscar_dados_empresa(setor: str) -> str:
    """Busca dados internos da empresa por setor. Setores: vendas, rh, financeiro"""
    dados_mock = {
        "vendas": "Total vendas mês: R$150.000. Meta: R$200.000. Progresso: 75%",
        "rh": "Funcionários: 45. Vagas abertas: 3. Turnover: 8%",
        "financeiro": "Receita: R$300.000. Despesas: R$220.000. Lucro: R$80.000"
    }
    return dados_mock.get(setor, f"Setor '{setor}' não encontrado")

# === 2. Criar o agente ===

llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)
tools = [calcular, buscar_dados_empresa]

# Prompt ReAct padrão (baixa do hub do LangChain)
prompt = hub.pull("hwchase17/react")

agente = create_react_agent(llm, tools, prompt)
executor = AgentExecutor(agente, tools, verbose=True, max_iterations=5)

# === 3. Executar ===

resultado = executor.invoke({
    "input": "Qual é o lucro da empresa e quanto representa em percentual da receita?"
})
print(resultado["output"])
```

### Agente com memória
```python
from langchain.memory import ConversationBufferMemory
from langchain.agents import create_react_agent, AgentExecutor

memory = ConversationBufferMemory(
    memory_key="chat_history",
    return_messages=True
)

executor = AgentExecutor(
    agent=agente,
    tools=tools,
    memory=memory,
    verbose=True,
    max_iterations=10
)

# Conversa com memória
resposta1 = executor.invoke({"input": "Meu nome é João"})
resposta2 = executor.invoke({"input": "Qual é o meu nome?"})  # agente lembra!
print(resposta2["output"])  # → "Seu nome é João"
```

---

## Ferramentas Personalizadas

### Tool com validação (Pydantic)
```python
from langchain.tools import BaseTool
from pydantic import BaseModel, Field
from typing import Type

class BuscarProdutoInput(BaseModel):
    nome: str = Field(description="Nome do produto para buscar")
    categoria: str = Field(description="Categoria: eletronicos, roupas, alimentos")

class BuscarProdutoTool(BaseTool):
    name: str = "buscar_produto"
    description: str = "Busca informações de produtos no catálogo da empresa"
    args_schema: Type[BaseModel] = BuscarProdutoInput
    
    def _run(self, nome: str, categoria: str) -> str:
        # Aqui você conectaria com seu banco de dados real
        return f"Produto '{nome}' na categoria '{categoria}': R$99,90, estoque: 15 unidades"
    
    async def _arun(self, nome: str, categoria: str) -> str:
        return self._run(nome, categoria)
```

### Tool para executar código Python
```python
from langchain_experimental.tools import PythonREPLTool

python_tool = PythonREPLTool()

# O agente pode escrever e executar código Python
resultado = python_tool.run("""
import pandas as pd
dados = {'vendas': [100, 200, 150, 300], 'mes': ['Jan', 'Fev', 'Mar', 'Abr']}
df = pd.DataFrame(dados)
print(f"Total: {df['vendas'].sum()}")
print(f"Média: {df['vendas'].mean()}")
""")
print(resultado)
```

---

## Multi-Agente — Agentes Colaborando

```python
from langchain.agents import AgentExecutor
from langchain_openai import ChatOpenAI

# Agente pesquisador
agente_pesquisa = AgentExecutor(
    agent=create_react_agent(llm, [buscar_web, ler_pdf], prompt),
    tools=[buscar_web, ler_pdf],
    verbose=True
)

# Agente escritor
agente_escritor = AgentExecutor(
    agent=create_react_agent(llm, [escrever_arquivo], prompt),
    tools=[escrever_arquivo],
    verbose=True
)

# Coordenador
def coordenar_tarefa(objetivo: str):
    print("🔍 Pesquisador buscando informações...")
    pesquisa = agente_pesquisa.invoke({"input": f"Pesquise sobre: {objetivo}"})
    
    print("✍️ Escritor criando relatório...")
    relatorio = agente_escritor.invoke({
        "input": f"Com base nessas informações: {pesquisa['output']}\nEscreva um relatório sobre {objetivo}"
    })
    
    return relatorio["output"]

resultado = coordenar_tarefa("tendências de IA em 2025")
```

---

## Tipos de Agentes

### 1. Agente Zero-Shot
Decide o que fazer sem exemplos prévios. Baseado apenas no raciocínio do modelo.

### 2. Agente Few-Shot
Recebe exemplos de como agir em situações similares.

### 3. Agente com Plano Fixo
Segue um plano pré-definido, mas usa IA em cada etapa.

```python
# Plano fixo com IA em cada etapa
def pipeline_relatorio(setor: str):
    steps = [
        ("coletar_dados", f"Colete dados do setor {setor}"),
        ("analisar", "Analise os dados coletados e identifique tendências"),
        ("recomendar", "Com base na análise, gere 3 recomendações"),
        ("formatar", "Formate tudo em um relatório executivo"),
    ]
    
    contexto = ""
    for step_nome, instrucao in steps:
        print(f"🔄 Executando: {step_nome}")
        resultado = llm.invoke(instrucao + f"\n\nContexto anterior:\n{contexto}")
        contexto += f"\n\n[{step_nome}]:\n{resultado.content}"
    
    return contexto
```

### 4. Agente Reflexivo (Self-Critique)
Gera uma resposta e depois a avalia.

```python
def agente_reflexivo(tarefa: str) -> str:
    # Geração inicial
    resposta_inicial = llm.invoke(f"Execute a tarefa: {tarefa}")
    
    # Auto-crítica
    critica = llm.invoke(f"""
    Tarefa original: {tarefa}
    Resposta gerada: {resposta_inicial.content}
    
    Avalie a resposta: ela está completa? Tem erros? O que pode melhorar?
    Responda com: APROVADO ou MELHORAR: [motivo]
    """)
    
    if "MELHORAR" in critica.content:
        motivo = critica.content.split("MELHORAR:")[1].strip()
        
        # Refina a resposta
        resposta_final = llm.invoke(f"""
        Tarefa: {tarefa}
        Resposta anterior: {resposta_inicial.content}
        Problema identificado: {motivo}
        
        Gere uma versão melhorada:
        """)
        return resposta_final.content
    
    return resposta_inicial.content
```

---

## Memória de Longo Prazo com Vetores

```python
from langchain_community.vectorstores import Chroma
from langchain_openai import OpenAIEmbeddings
from langchain.memory import VectorStoreRetrieverMemory

# Memória que persiste entre sessões
embeddings = OpenAIEmbeddings()
vectorstore = Chroma(persist_directory="./memoria_agente", embedding_function=embeddings)

retriever = vectorstore.as_retriever(search_kwargs={"k": 3})
memoria_longa = VectorStoreRetrieverMemory(retriever=retriever)

# Salvar informação importante
memoria_longa.save_context(
    inputs={"input": "Qual é o nome do cliente?"},
    outputs={"output": "O cliente se chama Carlos Silva da empresa ABC Ltda"}
)

# Recuperar em sessão futura
docs = retriever.invoke("informações sobre o cliente")
```

---

## Controlando Agentes — Guardrails

```python
from langchain.agents import AgentExecutor

executor = AgentExecutor(
    agent=agente,
    tools=tools,
    max_iterations=10,          # evita loop infinito
    max_execution_time=60,      # timeout de 60 segundos
    handle_parsing_errors=True, # não quebra em erro de parsing
    early_stopping_method="generate",  # para o agente de forma segura
    verbose=True
)

# Interceptor para validar ações perigosas
def validar_acao(acao: str, input_acao: str) -> bool:
    """Retorna False para bloquear a ação"""
    acoes_proibidas = ["deletar_banco", "enviar_email_em_massa", "executar_sistema"]
    
    if acao in acoes_proibidas:
        print(f"⚠️ Ação bloqueada: {acao}")
        return False
    
    return True
```

---

## Quando Usar Agentes vs Chains

| Situação | Use |
|---|---|
| Fluxo bem definido, passos fixos | Chain |
| Precisa decidir quais ferramentas usar | Agente |
| Precisa iterar até conseguir um resultado | Agente |
| Precisa lidar com situações imprevisíveis | Agente |
| Performance crítica, baixa latência | Chain |
| Custo controlado é prioridade | Chain |

---

## Checklist: Agentes

- [ ] Entender o ciclo Percebe → Raciocina → Age → Observa
- [ ] Criar uma tool simples com `@tool`
- [ ] Criar um AgentExecutor com LangChain
- [ ] Implementar agente com 3+ ferramentas diferentes
- [ ] Adicionar memória de curta duração à conversa
- [ ] Implementar guardrails (max_iterations, timeout)
- [ ] Criar agente reflexivo com auto-crítica
- [ ] Entender a diferença entre agentes e chains

---

## Recursos

- [LangChain Agents Docs](https://python.langchain.com/docs/modules/agents/)
- [ReAct Paper](https://arxiv.org/abs/2210.03629) — paper original do padrão ReAct
- [LangGraph](https://langchain-ai.github.io/langgraph/) — framework para agentes com estado (próximo nível)
- Curso: Functions, Tools and Agents with LangChain — DeepLearning.AI (gratuito)
