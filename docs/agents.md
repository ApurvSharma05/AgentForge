# Architecture Overview

```text
┌────────────────────┐
│      User Input    │
└─────────┬──────────┘
          ↓
┌────────────────────┐
│    Search Agent    │
│ Finds Web Sources  │
└─────────┬──────────┘
          ↓
┌────────────────────┐
│    Reader Agent    │
│ Extracts Content   │
└─────────┬──────────┘
          ↓
┌────────────────────┐
│    Writer Agent    │
│ Creates Report     │
└─────────┬──────────┘
          ↓
┌────────────────────┐
│   Critique Agent   │
│ Improves Quality   │
└─────────┬──────────┘
          ↓
┌────────────────────┐
│   Final Research   │
└────────────────────┘
```

---

# Core Features

### Multi-Agent Collaboration

AgentForge uses a role-based architecture where every agent contributes to a specific stage of the research process. This separation of responsibilities improves clarity, reduces redundancy, and creates a more structured system compared to single-prompt workflows.

### Intelligent Web Discovery

The SearchAgent identifies relevant sources from across the web using query-driven retrieval. Instead of relying on manually curated links, the system dynamically gathers resources aligned with the user's research topic.

### Structured Content Extraction

The ReaderAgent processes webpages by removing unnecessary HTML elements and extracting meaningful textual information. This ensures that downstream agents work only with clean, usable content.

### AI-Powered Report Generation

The WriterAgent transforms fragmented research into coherent reports with organized sections, summaries, and references. The goal is not only generation but readability and logical flow.

### Quality Assurance Through Critique

The CritiqueAgent acts as a validation layer. It reviews generated outputs to identify weak structure, missing context, or incomplete analysis before the final response is delivered.

### Modular and Extensible Design

Each component functions independently, allowing developers to extend the system by adding new agents, replacing APIs, or integrating alternative workflows without redesigning the entire architecture.

---

# Project Structure

```bash
agentforge/
│
├── base_agent.py             # Shared abstract base class for all agents
├── search_agent.py           # SerpAPI search agent with tenacity exponential backoff
├── reader_agent.py           # BeautifulSoup scraping agent with parallel ThreadPoolExecutor
├── writer_agent.py           # Groq Llama-3.3-70B report drafting agent with token cost guard
├── critique_agent.py         # Structured Pydantic critique agent with 1-10 quality rubric
├── pipeline.py               # Orchestrator managing sequential execution and logging
├── agent_manager.py          # Dynamic agent registry and lifecycle manager
├── api.py                    # FastAPI REST serving layer (/health, /research)
├── app.py                    # Dark-themed Streamlit interactive web application
├── config.py                 # Configuration and environment variable loader
├── utils.py                  # Shared helpers for logging, formatting, and file export
├── tests/                    # Comprehensive unit and integration test suite (30 tests)
│   ├── test_search_agent.py
│   ├── test_reader_agent.py
│   ├── test_writer_agent.py
│   ├── test_critique_agent.py
│   ├── test_pipeline.py
│   └── test_api.py
├── eval/                     # Evaluation benchmark suite with golden topics
│   └── run_eval.py
├── Dockerfile                # Production container deployment definition
├── requirements_minimal.txt  # Curated, lightweight dependencies list
├── requirements.txt          # Full locked environment dependencies
├── .env.example              # Template environment variables (safe for version control)
└── README.md                 # System documentation
```

---

# Meet The Agents

## BaseAgent

The foundation layer.

Every agent inherits from this class to maintain consistent structure.

### Responsibilities

* Shared execution workflow
* Input validation
* Error handling
* Unified response formatting

---

## SearchAgent

The researcher of the system.

SearchAgent explores the web and finds useful resources based on user queries.

### Responsibilities

* Internet search
* URL collection
* Metadata retrieval
* Query processing

### Powered By

* SerpAPI

---

## ReaderAgent

The reader of the team.

ReaderAgent opens webpages and extracts meaningful content.

### Responsibilities

* HTML parsing
* Content cleaning
* Text extraction
* Multi-page support

### Technologies

* requests
* BeautifulSoup

---

## WriterAgent

The storyteller.

WriterAgent transforms scattered research into structured knowledge.

### Responsibilities

* Summarization
* Report generation
* Markdown formatting
* Structured writing

### Example Output

```markdown
# Research Topic

## Overview

## Key Insights

## Findings

## References
```

---

## CritiqueAgent

The quality controller.

Before final output, CritiqueAgent reviews generated content for gaps and improvements.

### Responsibilities

* Quality checking
* Structural review
* Missing information detection
* Feedback generation

---
