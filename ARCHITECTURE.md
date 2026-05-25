# Agentic RAG — Architecture

## 1. High-Level System Overview

```mermaid
flowchart TD
    User["👤 User"]
    OWUI["🖥️ Open WebUI\n(port 3000)"]
    Gradio["🎛️ Gradio UI\n(port 7860)"]
    CLI["⌨️ agent_cli.py\n(Terminal)"]

    FastAPI["⚙️ FastAPI Backend\nmain.py\n(port 8000)"]

    OAI["🔌 openai_compat.py\n(OpenAI-compatible layer)"]
    A2A["🤝 a2a_handler.py\n(Agent-to-Agent Protocol)"]

    Agent["🧠 LocalRAGAgent\nlocal_rag_agent.py"]

    Planner["📋 PlannerAgent\nBreaks question into steps"]
    Researcher["🔍 ResearchAgent\nSearches vector store"]
    Writer["✍️ WriterAgent\nSynthesizes final answer"]

    Ensemble["⚡ RAGReasoningEnsemble\nrag_ensemble.py"]

    CoT["🔗 Chain of Thought"]
    ToT["🌳 Tree of Thoughts"]
    ReAct["🛠️ ReAct"]
    SR["🪞 Self-Reflection"]
    SC["🔄 Self-Consistency"]

    Vote["🗳️ Voting\nBest answer wins"]

    ChromaDB["🗄️ ChromaDB\nstore.py\n(Local Vector Store)"]
    OraDB["🏛️ Oracle AI DB 26ai\nOraDBVectorStore.py\n(Enterprise Vector Store)"]

    Ollama["🦙 Ollama\nLocal LLM\ngemma3:270m"]

    Logger["📊 OraDBEventLogger\nLogs all queries & answers"]

    User --> OWUI & Gradio & CLI
    OWUI -->|"OpenAI-format request"| OAI
    Gradio --> FastAPI
    CLI --> FastAPI
    OAI --> FastAPI
    FastAPI --> A2A
    FastAPI --> Agent

    Agent --> Planner --> Researcher --> Writer
    Researcher -->|"similarity search"| ChromaDB
    Researcher -->|"similarity search"| OraDB
    Writer --> Ensemble

    Ensemble --> CoT & ToT & ReAct & SR & SC
    CoT & ToT & ReAct & SR & SC --> Vote
    Vote -->|"best answer"| Ollama
    Ollama -->|"generated text"| FastAPI
    FastAPI --> Logger
    FastAPI -->|"streamed response"| User
```

---

## 2. Document Ingestion Pipeline

```mermaid
flowchart LR
    PDF["📄 PDF File"]
    WEB["🌐 Website URL"]
    REPO["💻 Git Repository"]

    PdfProc["pdf_processor.py\nDocling → parse layout\nOracleTextSplitter → chunk"]
    WebProc["web_processor.py\nTrafilatura → scrape & clean\nChunk by token size"]
    RepoProc["repo_processor.py\nGitIngest → clone & read\nChunk by file/function"]

    Embed["🔢 Embedding Model\nBAAI/bge-small-en-v1.5\n(384-dim vectors)"]

    PdfCol["pdf_collection"]
    WebCol["web_collection"]
    RepoCol["repo_collection"]
    GenCol["general_collection"]

    PDF --> PdfProc --> Embed --> PdfCol
    WEB --> WebProc --> Embed --> WebCol
    REPO --> RepoProc --> Embed --> RepoCol
    Embed --> GenCol

    PdfCol & WebCol & RepoCol & GenCol --> VStore["🗄️ Vector Store\nChromaDB / Oracle AI DB"]
```

---

## 3. Agent Collaboration Flow

```mermaid
sequenceDiagram
    actor User
    participant FastAPI as FastAPI (main.py)
    participant Agent as LocalRAGAgent
    participant Planner as PlannerAgent
    participant Researcher as ResearchAgent
    participant VectorStore as Vector Store
    participant Ensemble as RAGReasoningEnsemble
    participant LLM as Ollama LLM
    participant Logger as OraDBEventLogger

    User->>FastAPI: POST /query { question }
    FastAPI->>Agent: process(question)
    Agent->>Planner: plan(question)
    Planner->>LLM: "Break into 3-4 steps"
    LLM-->>Planner: [Step 1, Step 2, Step 3]
    Planner-->>Agent: steps[]

    loop For each step
        Agent->>Researcher: research(step)
        Researcher->>VectorStore: similarity_search(step)
        VectorStore-->>Researcher: top-k chunks
        Researcher->>LLM: "Analyze these chunks"
        LLM-->>Researcher: key findings
    end

    Agent->>Ensemble: run(question, rag_context, strategies)
    par Parallel reasoning
        Ensemble->>LLM: Chain of Thought prompt
        Ensemble->>LLM: Tree of Thoughts prompt
        Ensemble->>LLM: ReAct prompt
    end
    Ensemble->>Ensemble: vote on best answer
    Ensemble-->>Agent: winner answer

    Agent->>Logger: log(question, answer, strategy)
    Agent-->>FastAPI: final answer
    FastAPI-->>User: streamed response
```

---

## 4. Reasoning Strategies (RAGReasoningEnsemble)

```mermaid
flowchart TD
    Q["❓ Question + RAG Context"]

    Q --> S1["🔗 Chain of Thought (CoT)\nStep-by-step reasoning\nLet me think..."]
    Q --> S2["🌳 Tree of Thoughts (ToT)\nExplore multiple branches\nWhat if A? What if B?"]
    Q --> S3["🛠️ ReAct\nReasoning + Action\nThink → Act → Observe → Repeat"]
    Q --> S4["🪞 Self-Reflection\nGenerate → Critique → Revise"]
    Q --> S5["🔄 Self-Consistency\nGenerate N times → majority vote"]
    Q --> S6["🧩 Decomposed Prompting\nBreak into sub-questions"]
    Q --> S7["📈 Least-to-Most\nSimple → Complex"]

    S1 & S2 & S3 & S4 & S5 & S6 & S7 --> V["🗳️ Ensemble Voting\nBest answer wins"]
    V --> A["✅ Final Answer"]
```

---

## 5. Storage Layer

```mermaid
flowchart LR
    subgraph Local["Local (No setup needed)"]
        Chroma["ChromaDB\nstore.py\npersisted in ./embeddings/"]
        subgraph cols1["Collections"]
            C1["pdf_documents"]
            C2["web_documents"]
            C3["repository_documents"]
            C4["general_knowledge"]
        end
        Chroma --- cols1
    end

    subgraph Enterprise["Enterprise (Oracle DB required)"]
        OraDB["Oracle AI Database 26ai\nOraDBVectorStore.py"]
        subgraph cols2["Collections"]
            O1["pdf_documents"]
            O2["web_documents"]
            O3["repository_documents"]
            O4["general_knowledge"]
        end
        OraDB --- cols2
    end

    Query["🔍 Similarity Search\n(cosine distance)"] --> Chroma & OraDB
    Chroma & OraDB --> Results["📋 Top-K Chunks\nreturned to agent"]
```

---

## 6. File & Folder Map

```mermaid
mindmap
  root((agentic_rag))
    run_app.py
      Starts FastAPI port 8000
      Starts Gradio port 7860
      Starts Open WebUI port 3000
    src/
      main.py
        FastAPI app
        All HTTP routes
        Wires all components
      Ingestion
        pdf_processor.py
          Docling parser
          OracleTextSplitter
        web_processor.py
          Trafilatura scraper
        repo_processor.py
          GitIngest
      Storage
        store.py
          ChromaDB backend
          4 collections
        OraDBVectorStore.py
          Oracle AI DB backend
      Agents
        local_rag_agent.py
          Orchestrator
          Runs agent pipeline
        agents/agent_factory.py
          PlannerAgent
          ResearchAgent
          WriterAgent
      Reasoning
        reasoning/rag_ensemble.py
          8 strategies
          Parallel execution
          Voting mechanism
      Protocol
        openai_compat.py
          Fake OpenAI API
          Powers Open WebUI
        a2a_handler.py
          Agent to Agent protocol
      Observability
        OraDBEventLogger.py
          Query logging
          Answer logging
        live_logs.py
          WebSocket log stream
    k8s/
      Kubernetes manifests
      Deployment configs
    tf/
      Terraform infra
      Cloud provisioning
    tests/
      pytest test suites
```
