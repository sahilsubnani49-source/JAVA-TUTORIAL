# LangChain: The Complete Tutorial

> **A comprehensive guide to building LLM-powered applications with LangChain**

---

## Table of Contents

1. [What is LangChain?](#1-what-is-langchain)
2. [Architecture Overview](#2-architecture-overview)
3. [Installation & Setup](#3-installation--setup)
4. [Core Component: Models](#4-core-component-models)
5. [Core Component: Prompts](#5-core-component-prompts)
6. [Core Component: Chains (LCEL)](#6-core-component-chains-lcel)
7. [Core Component: Memory](#7-core-component-memory)
8. [Core Component: Agents & Tools](#8-core-component-agents--tools)
9. [Core Component: Retrievers & RAG](#9-core-component-retrievers--rag)
10. [Practical Use Cases](#10-practical-use-cases)
11. [Getting Started: Your First App](#11-getting-started-your-first-app)
12. [Best Practices](#12-best-practices)

---

## 1. What is LangChain?

LangChain is an open-source framework for building applications powered by Large Language Models (LLMs). Introduced in 2022 by Harrison Chase, it provides a standardised set of abstractions and components that make it easy to:

- **Connect** LLMs to external data sources (databases, files, APIs)
- **Chain** multiple LLM calls and processing steps together
- **Build agents** that can reason and use tools autonomously
- **Add memory** so applications remember previous interactions
- **Evaluate and monitor** LLM application quality

**Why LangChain?** Without a framework, building an LLM app means writing boilerplate for API calls, prompt management, output parsing, tool execution, and state tracking — all from scratch. LangChain packages all of that into composable, reusable components.

```
User Query
    ↓
[LangChain Application]
    ├── Prompt Templates   → formats the query
    ├── LLM / Chat Model   → calls the AI
    ├── Output Parsers     → structures the response
    ├── Memory             → remembers past turns
    ├── Tools / Agents     → executes actions
    └── Retrievers         → fetches relevant context
    ↓
Structured Response
```

---

## 2. Architecture Overview

LangChain is organised into several packages. Understanding the package structure prevents confusion:

| Package | Purpose |
|---|---|
| `langchain-core` | Base abstractions: Runnables, Messages, PromptTemplates |
| `langchain` | High-level chains, agents, memory — the main framework |
| `langchain-community` | 300+ third-party integrations (vector DBs, LLM providers, tools) |
| `langchain-openai` | First-party OpenAI integration |
| `langchain-anthropic` | First-party Anthropic/Claude integration |
| `langgraph` | Stateful, cyclical multi-agent graphs (covered separately) |
| `langserve` | Deploy LangChain apps as REST APIs |

### The Runnable Interface — LangChain's backbone

Every component in LangChain implements the **Runnable** interface. This gives every component the same API:

```python
runnable.invoke(input)          # single synchronous call
runnable.batch([input1, input2]) # parallel batch processing
await runnable.ainvoke(input)   # async single call
runnable.stream(input)          # streaming token-by-token output
```

Because everything is a Runnable, components are composable using the pipe operator `|`.

---

## 3. Installation & Setup

```bash
# Core packages
pip install langchain langchain-core langchain-community

# LLM provider (pick the one you use)
pip install langchain-openai      # OpenAI / GPT-4
pip install langchain-anthropic   # Anthropic / Claude
pip install langchain-google-genai # Google / Gemini

# Common utilities
pip install python-dotenv         # for .env file management
pip install chromadb              # local vector database
pip install tiktoken              # token counting
```

### Environment configuration

```python
# .env file
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
LANGCHAIN_TRACING_V2=true        # optional: enable LangSmith tracing
LANGCHAIN_API_KEY=ls__...        # optional: LangSmith API key
```

```python
# In your Python file
from dotenv import load_dotenv
load_dotenv()  # loads .env automatically

import os
print(os.getenv("OPENAI_API_KEY"))  # verify it loaded
```

---

## 4. Core Component: Models

LangChain supports two types of models. Understanding the difference is important.

### 4.1 Chat Models (recommended — use these)

Chat models take a **list of messages** and return a single **AI message**. They are the modern standard.

```python
from langchain_openai import ChatOpenAI
from langchain_anthropic import ChatAnthropic
from langchain_core.messages import HumanMessage, SystemMessage, AIMessage

# Initialise a chat model
llm = ChatOpenAI(
    model="gpt-4o",
    temperature=0,        # 0 = deterministic, 1 = creative
    max_tokens=1024,
)

# Option 1: invoke with a list of messages
messages = [
    SystemMessage(content="You are a helpful Python tutor."),
    HumanMessage(content="Explain list comprehensions in one paragraph."),
]
response = llm.invoke(messages)
print(response.content)           # the AI's text response
print(response.response_metadata) # token usage, model info

# Option 2: invoke with a plain string (automatically wrapped)
response = llm.invoke("What is a closure in Python?")
print(response.content)
```

### 4.2 LLMs (legacy — text-in, text-out)

```python
from langchain_openai import OpenAI  # legacy, not chat model

llm = OpenAI(model="gpt-3.5-turbo-instruct", temperature=0.7)
result = llm.invoke("Complete this sentence: The best way to learn is")
print(result)  # returns a string, not a message object
```

### 4.3 Streaming responses

```python
# Stream tokens as they arrive — important for user-facing apps
llm = ChatOpenAI(model="gpt-4o", streaming=True)

for chunk in llm.stream("Write a haiku about Python programming."):
    print(chunk.content, end="", flush=True)
```

### 4.4 Binding tools to models

```python
from langchain_core.tools import tool

@tool
def get_weather(city: str) -> str:
    """Get current weather for a city."""
    return f"The weather in {city} is sunny, 22°C."

# Bind tools — model will decide when to call them
llm_with_tools = llm.bind_tools([get_weather])
response = llm_with_tools.invoke("What's the weather in Mumbai?")
print(response.tool_calls)  # [{"name": "get_weather", "args": {"city": "Mumbai"}}]
```

---

## 5. Core Component: Prompts

Prompts are the instructions you give to the LLM. LangChain provides template classes that make prompts dynamic, reusable, and composable.

### 5.1 ChatPromptTemplate — the modern standard

```python
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder

# Basic template with variables
prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a {role} assistant. Answer in {language}."),
    ("human", "{question}"),
])

# Format it — returns a list of messages
formatted = prompt.invoke({
    "role": "data science",
    "language": "simple English",
    "question": "What is overfitting?"
})
print(formatted.messages)

# Chain it directly with a model
chain = prompt | llm
response = chain.invoke({
    "role": "coding",
    "language": "English",
    "question": "What is a decorator in Python?"
})
print(response.content)
```

### 5.2 MessagesPlaceholder — for conversation history

```python
from langchain_core.prompts import MessagesPlaceholder

chat_prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a helpful assistant."),
    MessagesPlaceholder(variable_name="history"),  # ← inserts message list here
    ("human", "{input}"),
])

# Using it with actual conversation history
history = [
    HumanMessage(content="My name is Sahil."),
    AIMessage(content="Nice to meet you, Sahil! How can I help?"),
]

chain = chat_prompt | llm
response = chain.invoke({
    "history": history,
    "input": "What's my name?"
})
print(response.content)  # "Your name is Sahil."
```

### 5.3 Few-shot prompting

```python
from langchain_core.prompts import FewShotChatMessagePromptTemplate

# Define examples
examples = [
    {"input": "happy", "output": "sad"},
    {"input": "tall", "output": "short"},
    {"input": "fast", "output": "slow"},
]

example_prompt = ChatPromptTemplate.from_messages([
    ("human", "{input}"),
    ("ai", "{output}"),
])

few_shot_prompt = FewShotChatMessagePromptTemplate(
    example_prompt=example_prompt,
    examples=examples,
)

final_prompt = ChatPromptTemplate.from_messages([
    ("system", "Give the opposite of the word."),
    few_shot_prompt,
    ("human", "{input}"),
])

chain = final_prompt | llm
print(chain.invoke({"input": "hot"}).content)  # "cold"
```

### 5.4 Output Parsers

```python
from langchain_core.output_parsers import StrOutputParser, JsonOutputParser
from langchain_core.pydantic_v1 import BaseModel, Field
from typing import List

# 1. String parser — extract just the text
chain = prompt | llm | StrOutputParser()
result = chain.invoke({"role": "tutor", "language": "English", "question": "What is a list?"})
print(type(result))   # str, not AIMessage

# 2. JSON output parser with Pydantic schema
class BookRecommendation(BaseModel):
    title: str = Field(description="Book title")
    author: str = Field(description="Author name")
    reason: str = Field(description="Why you recommend it")

parser = JsonOutputParser(pydantic_object=BookRecommendation)

prompt_with_format = ChatPromptTemplate.from_messages([
    ("system", "You are a book recommender. {format_instructions}"),
    ("human", "Recommend one book about {topic}"),
]).partial(format_instructions=parser.get_format_instructions())

chain = prompt_with_format | llm | parser
result = chain.invoke({"topic": "machine learning"})
print(result)  # {"title": "...", "author": "...", "reason": "..."}
```

---

## 6. Core Component: Chains (LCEL)

**LCEL** (LangChain Expression Language) is the modern way to build chains using the pipe operator `|`. It replaces older classes like `LLMChain`, `SimpleSequentialChain`, etc.

### 6.1 Basic chain composition

```python
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

# Build: prompt → model → parser
chain = (
    ChatPromptTemplate.from_template("Summarise this text in one sentence: {text}")
    | ChatOpenAI(model="gpt-4o", temperature=0)
    | StrOutputParser()
)

result = chain.invoke({"text": "LangChain is a framework for building..."})
print(result)
```

### 6.2 Sequential chains — passing output forward

```python
from langchain_core.runnables import RunnablePassthrough

# Chain 1: translate to English
translate_prompt = ChatPromptTemplate.from_template(
    "Translate this to English: {text}"
)
translate_chain = translate_prompt | llm | StrOutputParser()

# Chain 2: summarise the translated text
summarise_prompt = ChatPromptTemplate.from_template(
    "Summarise in 1 sentence: {translated}"
)
summarise_chain = summarise_prompt | llm | StrOutputParser()

# Full pipeline: translate then summarise
full_chain = (
    {"translated": translate_chain}   # pass output as dict key
    | summarise_chain
)

result = full_chain.invoke({"text": "La inteligencia artificial está cambiando el mundo."})
print(result)
```

### 6.3 Branching with RunnableBranch

```python
from langchain_core.runnables import RunnableBranch, RunnableLambda

# Route to different chains based on input
branch = RunnableBranch(
    (
        lambda x: "code" in x["question"].lower(),
        ChatPromptTemplate.from_template("Answer this coding question: {question}") | llm | StrOutputParser()
    ),
    (
        lambda x: "math" in x["question"].lower(),
        ChatPromptTemplate.from_template("Solve this math problem step by step: {question}") | llm | StrOutputParser()
    ),
    # Default fallback
    ChatPromptTemplate.from_template("Answer this question: {question}") | llm | StrOutputParser()
)

print(branch.invoke({"question": "How do I code a binary search?"}))
print(branch.invoke({"question": "What is 25 * 48 math?"}))
print(branch.invoke({"question": "What is the capital of France?"}))
```

### 6.4 Parallel execution with RunnableParallel

```python
from langchain_core.runnables import RunnableParallel

# Run multiple chains simultaneously
parallel_chain = RunnableParallel(
    summary=ChatPromptTemplate.from_template("Summarise: {text}") | llm | StrOutputParser(),
    sentiment=ChatPromptTemplate.from_template("What is the sentiment of: {text}") | llm | StrOutputParser(),
    keywords=ChatPromptTemplate.from_template("List 5 keywords from: {text}") | llm | StrOutputParser(),
)

results = parallel_chain.invoke({"text": "LangChain makes building AI apps much easier and faster."})
print(results["summary"])    # the summary
print(results["sentiment"])  # positive / negative / neutral
print(results["keywords"])   # comma-separated keywords
```

### 6.5 RunnableLambda — custom functions in chains

```python
from langchain_core.runnables import RunnableLambda

def count_words(text: str) -> dict:
    return {"text": text, "word_count": len(text.split())}

def add_disclaimer(response: str) -> str:
    return f"{response}\n\n*Note: This is AI-generated content.*"

chain = (
    RunnableLambda(count_words)
    | ChatPromptTemplate.from_template(
        "Summarise this {word_count}-word text in one line: {text}"
    )
    | llm
    | StrOutputParser()
    | RunnableLambda(add_disclaimer)
)

result = chain.invoke("LangChain is a framework that helps developers build production-ready LLM applications quickly.")
print(result)
```

---

## 7. Core Component: Memory

LLMs are stateless — they don't remember previous conversations. Memory components persist and inject conversation history into the prompt.

### 7.1 In-memory conversation history (modern approach)

```python
from langchain_core.chat_history import InMemoryChatMessageHistory
from langchain_core.runnables.history import RunnableWithMessageHistory

# 1. Build the base chain
prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a helpful assistant. Be concise."),
    MessagesPlaceholder(variable_name="history"),
    ("human", "{input}"),
])
chain = prompt | llm | StrOutputParser()

# 2. Session-based history store
store = {}   # session_id → InMemoryChatMessageHistory

def get_session_history(session_id: str) -> InMemoryChatMessageHistory:
    if session_id not in store:
        store[session_id] = InMemoryChatMessageHistory()
    return store[session_id]

# 3. Wrap with message history
chain_with_history = RunnableWithMessageHistory(
    chain,
    get_session_history,
    input_messages_key="input",
    history_messages_key="history",
)

# 4. Use it — session_id groups conversation turns
config = {"configurable": {"session_id": "user-001"}}

response1 = chain_with_history.invoke({"input": "My name is Sahil."}, config)
print(response1)   # "Nice to meet you, Sahil!"

response2 = chain_with_history.invoke({"input": "What's my name?"}, config)
print(response2)   # "Your name is Sahil."

# Different session — no memory of Sahil
config2 = {"configurable": {"session_id": "user-002"}}
response3 = chain_with_history.invoke({"input": "What's my name?"}, config2)
print(response3)   # "I don't know your name. Could you tell me?"
```

### 7.2 Persistent memory with SQLite

```python
from langchain_community.chat_message_histories import SQLChatMessageHistory

def get_persistent_history(session_id: str):
    return SQLChatMessageHistory(
        session_id=session_id,
        connection="sqlite:///chat_history.db"   # persists to disk
    )

chain_with_db_memory = RunnableWithMessageHistory(
    chain,
    get_persistent_history,
    input_messages_key="input",
    history_messages_key="history",
)

# History survives application restarts!
chain_with_db_memory.invoke(
    {"input": "Remember: my favourite language is Python."},
    {"configurable": {"session_id": "sahil-main"}}
)
```

### 7.3 Trimming long conversations

```python
from langchain_core.messages import trim_messages

trimmer = trim_messages(
    max_tokens=2000,              # keep most recent messages within token budget
    strategy="last",              # keep the LAST N tokens
    token_counter=llm,            # use the model to count tokens
    include_system=True,          # always keep the system message
    allow_partial=False,
    start_on="human",             # always start with a human message
)

prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a helpful assistant."),
    MessagesPlaceholder(variable_name="history"),
    ("human", "{input}"),
])

chain_with_trim = (
    RunnablePassthrough.assign(history=lambda x: trimmer.invoke(x["history"]))
    | prompt
    | llm
    | StrOutputParser()
)
```

---

## 8. Core Component: Agents & Tools

Agents use LLMs as reasoning engines to decide which tools to call and in what order. Unlike chains (fixed sequence), agents dynamically plan their steps.

### 8.1 Defining tools

```python
from langchain_core.tools import tool
from langchain_community.tools import DuckDuckGoSearchRun
from langchain_community.tools.wikipedia.tool import WikipediaQueryRun
from langchain_community.utilities import WikipediaAPIWrapper

# 1. Custom tool using @tool decorator
@tool
def calculate(expression: str) -> str:
    """
    Evaluate a mathematical expression.
    Use this for any arithmetic or math calculation.
    Input should be a valid Python math expression like '2 + 2' or '10 * 5.5'.
    """
    try:
        result = eval(expression, {"__builtins__": {}}, {})
        return str(result)
    except Exception as e:
        return f"Error: {e}"

@tool
def get_current_time() -> str:
    """Returns the current date and time."""
    from datetime import datetime
    return datetime.now().strftime("%Y-%m-%d %H:%M:%S")

@tool
def search_database(query: str) -> str:
    """Search internal company database for employee or product information."""
    # In production, this would query a real database
    fake_db = {
        "CEO": "Jane Smith",
        "founded": "2020",
        "employees": "250",
    }
    for key, value in fake_db.items():
        if key.lower() in query.lower():
            return f"Found: {key} = {value}"
    return "No results found."

# 2. Pre-built community tools
search = DuckDuckGoSearchRun()
wikipedia = WikipediaQueryRun(api_wrapper=WikipediaAPIWrapper())

tools = [calculate, get_current_time, search_database, search, wikipedia]
```

### 8.2 Pre-built ReAct agent (recommended starting point)

```python
from langchain.agents import create_react_agent, AgentExecutor
from langchain import hub

# Pull the standard ReAct prompt from LangChain Hub
react_prompt = hub.pull("hwchase17/react")

# Create the agent
agent = create_react_agent(
    llm=ChatOpenAI(model="gpt-4o", temperature=0),
    tools=tools,
    prompt=react_prompt,
)

# Wrap in executor (handles the loop: reason → act → observe)
agent_executor = AgentExecutor(
    agent=agent,
    tools=tools,
    verbose=True,           # prints the reasoning steps
    max_iterations=10,      # safety limit — prevents infinite loops
    handle_parsing_errors=True,
)

# Run it
result = agent_executor.invoke({
    "input": "What is 15% of 2840, and what time is it now?"
})
print(result["output"])
```

### 8.3 Tool-calling agent (modern approach for OpenAI/Anthropic)

```python
from langchain.agents import create_tool_calling_agent

# Models with native tool calling (GPT-4, Claude, Gemini)
agent = create_tool_calling_agent(
    llm=ChatOpenAI(model="gpt-4o", temperature=0),
    tools=tools,
    prompt=ChatPromptTemplate.from_messages([
        ("system", "You are a helpful assistant with access to tools."),
        MessagesPlaceholder(variable_name="chat_history"),
        ("human", "{input}"),
        MessagesPlaceholder(variable_name="agent_scratchpad"),  # required
    ]),
)

agent_executor = AgentExecutor(
    agent=agent, tools=tools, verbose=True
)

result = agent_executor.invoke({
    "input": "Search Wikipedia for LangChain and summarise what it is.",
    "chat_history": [],
})
print(result["output"])
```

### 8.4 Agent with memory

```python
agent_with_memory = RunnableWithMessageHistory(
    agent_executor,
    get_session_history,
    input_messages_key="input",
    history_messages_key="chat_history",
)

config = {"configurable": {"session_id": "agent-session-1"}}
agent_with_memory.invoke({"input": "My budget is $500."}, config)
agent_with_memory.invoke({"input": "Calculate 20% of my budget."}, config)
# Agent remembers $500 from previous turn
```

---

## 9. Core Component: Retrievers & RAG

RAG (Retrieval-Augmented Generation) connects your LLM to your own documents. Instead of answering from training data, the LLM reads relevant passages retrieved from your knowledge base.

### 9.1 Building a vector store

```python
from langchain_community.document_loaders import PyPDFLoader, TextLoader, WebBaseLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_openai import OpenAIEmbeddings
from langchain_community.vectorstores import Chroma

# Step 1: Load documents
loader = PyPDFLoader("your_document.pdf")
# Or: TextLoader("notes.txt")
# Or: WebBaseLoader("https://docs.python.org/3/tutorial/")
docs = loader.load()

# Step 2: Split into chunks
splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,          # characters per chunk
    chunk_overlap=200,        # overlap between chunks (preserves context)
    separators=["\n\n", "\n", ". ", " ", ""],
)
splits = splitter.split_documents(docs)
print(f"Created {len(splits)} chunks from {len(docs)} pages")

# Step 3: Embed and store
embeddings = OpenAIEmbeddings(model="text-embedding-3-small")
vectorstore = Chroma.from_documents(
    documents=splits,
    embedding=embeddings,
    persist_directory="./chroma_db",  # persists to disk
)

# Step 4: Create retriever
retriever = vectorstore.as_retriever(
    search_type="similarity",      # or "mmr" for diverse results
    search_kwargs={"k": 5},        # return top 5 chunks
)

# Test the retriever
docs = retriever.invoke("What is machine learning?")
for doc in docs:
    print(doc.page_content[:200])
```

### 9.2 Building the RAG chain

```python
from langchain_core.runnables import RunnablePassthrough

def format_docs(docs):
    """Convert list of documents to a single context string."""
    return "\n\n".join(doc.page_content for doc in docs)

rag_prompt = ChatPromptTemplate.from_template("""
You are an assistant for question-answering tasks.
Use the following retrieved context to answer the question.
If you don't know the answer from the context, say so — don't make things up.
Keep your answer concise and to the point.

Context:
{context}

Question: {question}

Answer:
""")

# Full RAG chain
rag_chain = (
    {
        "context": retriever | format_docs,   # retrieve → format
        "question": RunnablePassthrough(),    # pass question through unchanged
    }
    | rag_prompt
    | llm
    | StrOutputParser()
)

answer = rag_chain.invoke("What does the document say about neural networks?")
print(answer)
```

### 9.3 Conversational RAG with memory

```python
from langchain.chains import create_history_aware_retriever, create_retrieval_chain
from langchain.chains.combine_documents import create_stuff_documents_chain

# Step 1: Make the retriever history-aware
# (rephrases follow-up questions using conversation history)
contextualize_prompt = ChatPromptTemplate.from_messages([
    ("system", """Given a chat history and the latest user question which might
     reference context in the chat history, formulate a standalone question
     which can be understood without the chat history."""),
    MessagesPlaceholder("chat_history"),
    ("human", "{input}"),
])

history_aware_retriever = create_history_aware_retriever(
    llm, retriever, contextualize_prompt
)

# Step 2: Build the QA chain
qa_prompt = ChatPromptTemplate.from_messages([
    ("system", "Answer the question using the context below.\n\nContext:\n{context}"),
    MessagesPlaceholder("chat_history"),
    ("human", "{input}"),
])
qa_chain = create_stuff_documents_chain(llm, qa_prompt)

# Step 3: Combine into a retrieval chain
conversational_rag = create_retrieval_chain(history_aware_retriever, qa_chain)

# Step 4: Add session memory
rag_with_memory = RunnableWithMessageHistory(
    conversational_rag,
    get_session_history,
    input_messages_key="input",
    history_messages_key="chat_history",
    output_messages_key="answer",
)

config = {"configurable": {"session_id": "rag-session-1"}}
r1 = rag_with_memory.invoke({"input": "What is the document about?"}, config)
print(r1["answer"])

r2 = rag_with_memory.invoke({"input": "Can you elaborate on that?"}, config)
print(r2["answer"])  # uses history to understand "that"
```

---

## 10. Practical Use Cases

### Use Case 1 — Document Q&A Chatbot

```python
"""
Complete document Q&A chatbot: upload a PDF, ask questions about it.
"""
from langchain_community.document_loaders import PyPDFLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from langchain_community.vectorstores import Chroma
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnablePassthrough
from langchain_core.chat_history import InMemoryChatMessageHistory
from langchain_core.runnables.history import RunnableWithMessageHistory

def build_document_qa_bot(pdf_path: str):
    # 1. Load & chunk the PDF
    docs = PyPDFLoader(pdf_path).load()
    chunks = RecursiveCharacterTextSplitter(
        chunk_size=800, chunk_overlap=150
    ).split_documents(docs)

    # 2. Index into vector store
    vectorstore = Chroma.from_documents(
        chunks, OpenAIEmbeddings(model="text-embedding-3-small")
    )
    retriever = vectorstore.as_retriever(search_kwargs={"k": 4})

    # 3. Build RAG chain with memory
    llm = ChatOpenAI(model="gpt-4o", temperature=0)

    prompt = ChatPromptTemplate.from_messages([
        ("system", """You are an expert document analyst.
         Answer questions based only on this context:
         {context}
         If the answer isn't in the context, say "I couldn't find that in the document." """),
        MessagesPlaceholder("history"),
        ("human", "{input}"),
    ])

    def format_docs(docs):
        return "\n\n---\n\n".join(d.page_content for d in docs)

    chain = (
        {
            "context": retriever | format_docs,
            "input": RunnablePassthrough(),
            "history": RunnablePassthrough(),
        }
        | prompt | llm | StrOutputParser()
    )

    store = {}
    def get_history(session_id):
        if session_id not in store:
            store[session_id] = InMemoryChatMessageHistory()
        return store[session_id]

    return RunnableWithMessageHistory(
        chain, get_history,
        input_messages_key="input",
        history_messages_key="history",
    )

# Usage
bot = build_document_qa_bot("research_paper.pdf")
config = {"configurable": {"session_id": "user-1"}}
print(bot.invoke({"input": "What is the main hypothesis?"}, config))
print(bot.invoke({"input": "What evidence supports it?"}, config))
```

### Use Case 2 — Structured Data Extraction

```python
"""
Extract structured information from unstructured text.
"""
from langchain_core.pydantic_v1 import BaseModel, Field
from langchain_core.output_parsers import JsonOutputParser
from typing import List, Optional

class JobPosting(BaseModel):
    company: str = Field(description="Company name")
    role: str = Field(description="Job title")
    location: str = Field(description="Work location")
    salary_range: Optional[str] = Field(description="Salary range if mentioned")
    required_skills: List[str] = Field(description="List of required technical skills")
    experience_years: Optional[int] = Field(description="Years of experience required")
    remote: bool = Field(description="Whether remote work is allowed")

parser = JsonOutputParser(pydantic_object=JobPosting)

extract_prompt = ChatPromptTemplate.from_messages([
    ("system", "Extract job posting details from the text. {format_instructions}"),
    ("human", "{text}"),
]).partial(format_instructions=parser.get_format_instructions())

extraction_chain = extract_prompt | ChatOpenAI(model="gpt-4o", temperature=0) | parser

job_text = """
    Senior ML Engineer at TechCorp in Bangalore (hybrid). We offer ₹25-40 LPA.
    You need 4+ years of experience with Python, TensorFlow, PyTorch, and AWS.
    Some remote flexibility available for the right candidate.
"""

result = extraction_chain.invoke({"text": job_text})
print(result)
# {'company': 'TechCorp', 'role': 'Senior ML Engineer', 'location': 'Bangalore',
#  'salary_range': '₹25-40 LPA', 'required_skills': ['Python', 'TensorFlow', ...],
#  'experience_years': 4, 'remote': True}
```

### Use Case 3 — Multi-step Research Agent

```python
"""
Agent that researches a topic: searches the web, reads Wikipedia,
synthesises findings into a structured report.
"""
from langchain_community.tools import DuckDuckGoSearchRun, WikipediaQueryRun
from langchain_community.utilities import WikipediaAPIWrapper
from langchain.agents import create_tool_calling_agent, AgentExecutor
from langchain_core.tools import tool
from langchain_openai import ChatOpenAI

@tool
def summarise_findings(findings: str) -> str:
    """
    Synthesise research findings into a structured report.
    Call this as the final step after gathering all information.
    """
    summary_chain = (
        ChatPromptTemplate.from_template(
            "Create a structured 3-section report from these findings:\n{findings}"
        )
        | ChatOpenAI(model="gpt-4o")
        | StrOutputParser()
    )
    return summary_chain.invoke({"findings": findings})

tools = [DuckDuckGoSearchRun(), WikipediaQueryRun(api_wrapper=WikipediaAPIWrapper()), summarise_findings]

research_prompt = ChatPromptTemplate.from_messages([
    ("system", """You are a research assistant. For any research task:
     1. Search the web for recent information
     2. Check Wikipedia for background context
     3. Synthesise everything using the summarise_findings tool
     Always call summarise_findings as your final step."""),
    ("human", "{input}"),
    MessagesPlaceholder("agent_scratchpad"),
])

agent = create_tool_calling_agent(ChatOpenAI(model="gpt-4o"), tools, research_prompt)
executor = AgentExecutor(agent=agent, tools=tools, verbose=True, max_iterations=8)

result = executor.invoke({"input": "Research the current state of quantum computing."})
print(result["output"])
```

---

## 11. Getting Started: Your First App

Here is a complete, minimal LangChain app you can run immediately after installing the packages:

```python
"""
my_first_langchain_app.py
A complete beginner-friendly LangChain app demonstrating all core concepts.
Run: python my_first_langchain_app.py
"""

from dotenv import load_dotenv
load_dotenv()

from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain_core.output_parsers import StrOutputParser
from langchain_core.chat_history import InMemoryChatMessageHistory
from langchain_core.runnables.history import RunnableWithMessageHistory

# ── 1. Model ──────────────────────────────────────────────────
llm = ChatOpenAI(model="gpt-4o-mini", temperature=0.7)

# ── 2. Prompt ─────────────────────────────────────────────────
prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a friendly AI tutor specialising in {subject}. Be encouraging and concise."),
    MessagesPlaceholder(variable_name="history"),
    ("human", "{input}"),
])

# ── 3. Chain ──────────────────────────────────────────────────
chain = prompt | llm | StrOutputParser()

# ── 4. Memory ─────────────────────────────────────────────────
store = {}

def get_history(session_id: str) -> InMemoryChatMessageHistory:
    if session_id not in store:
        store[session_id] = InMemoryChatMessageHistory()
    return store[session_id]

chatbot = RunnableWithMessageHistory(
    chain,
    get_history,
    input_messages_key="input",
    history_messages_key="history",
)

# ── 5. Run the chatbot ────────────────────────────────────────
config = {"configurable": {"session_id": "learner-001"}}

print("=" * 60)
print("AI Tutor — Type 'quit' to exit")
print("=" * 60)

while True:
    user_input = input("\nYou: ").strip()
    if user_input.lower() in ["quit", "exit", "q"]:
        print("Goodbye! Keep learning!")
        break
    if not user_input:
        continue

    response = chatbot.invoke(
        {"input": user_input, "subject": "Python programming"},
        config=config
    )
    print(f"\nTutor: {response}")
```

---

## 12. Best Practices

### Performance

```python
# Use async for concurrent requests
import asyncio

async def batch_process(questions: list[str]) -> list[str]:
    chain = ChatPromptTemplate.from_template("Answer: {q}") | llm | StrOutputParser()
    tasks = [chain.ainvoke({"q": q}) for q in questions]
    return await asyncio.gather(*tasks)

# Use .batch() for multiple inputs
results = chain.batch([{"q": q} for q in questions], config={"max_concurrency": 5})
```

### Observability with LangSmith

```python
# Set these environment variables to enable automatic tracing
# LANGCHAIN_TRACING_V2=true
# LANGCHAIN_API_KEY=ls__...
# LANGCHAIN_PROJECT=my-project

# Every chain.invoke() call is now logged to LangSmith dashboard:
# - Full prompt sent to the LLM
# - Complete response
# - Token usage and cost
# - Latency per step
# - Errors and retries
```

### Error handling and retries

```python
from langchain_core.runnables import RunnableRetry

# Automatically retry failed LLM calls
reliable_chain = (
    prompt
    | llm.with_retry(stop_after_attempt=3, wait_exponential_jitter=True)
    | StrOutputParser()
)

# Add fallback — use a cheaper model if primary fails
chain_with_fallback = ChatOpenAI(model="gpt-4o").with_fallbacks([
    ChatOpenAI(model="gpt-4o-mini"),
    ChatAnthropic(model="claude-haiku-4-5-20251001"),
])
```

### Caching

```python
from langchain_community.cache import InMemoryCache, SQLiteCache
from langchain.globals import set_llm_cache

# Cache identical prompts — avoid re-calling the API for the same input
set_llm_cache(InMemoryCache())               # fast, lost on restart
set_llm_cache(SQLiteCache("llm_cache.db"))   # persistent, survives restarts

# Now identical invoke() calls return cached results instantly
result1 = llm.invoke("What is 2 + 2?")  # calls API
result2 = llm.invoke("What is 2 + 2?")  # returns from cache — no API call!
```

### Security

```python
# Never expose API keys in code — always use environment variables
# Bad:
llm = ChatOpenAI(api_key="sk-abc123...")  # ❌ hard-coded

# Good:
import os
llm = ChatOpenAI(api_key=os.getenv("OPENAI_API_KEY"))  # ✅ from env

# Sanitise user input before passing to SQL or code execution tools
# Set max_iterations on all AgentExecutors to prevent runaway agents
# Use interrupt_before in LangGraph for human approval of sensitive actions
```

---

## Quick Reference Card

| Concept | Class | Use when |
|---|---|---|
| Chat model | `ChatOpenAI`, `ChatAnthropic` | Any LLM call |
| Prompt | `ChatPromptTemplate` | Structure your input |
| Parser | `StrOutputParser`, `JsonOutputParser` | Structure model output |
| Chain | `prompt \| llm \| parser` | Sequential processing |
| Memory | `RunnableWithMessageHistory` | Multi-turn conversations |
| Agent | `create_tool_calling_agent` | Dynamic tool use |
| Tool | `@tool` decorator | Give agent capabilities |
| Retriever | `vectorstore.as_retriever()` | Search your documents |
| RAG | `create_retrieval_chain` | Document Q&A |

---

## Next Steps

1. **[LangSmith](https://smith.langchain.com)** — observability and evaluation platform
2. **[LangGraph](https://langchain-ai.github.io/langgraph/)** — stateful multi-agent systems (builds on LangChain)
3. **[LangChain Hub](https://smith.langchain.com/hub)** — community prompt library
4. **[LangServe](https://github.com/langchain-ai/langserve)** — deploy chains as production REST APIs
5. **[Official Docs](https://python.langchain.com/docs/get_started/introduction)** — always the most up-to-date reference

---

*Tutorial version: LangChain v0.3+, Python 3.10+*
