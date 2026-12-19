# AgentForge

Research a question with agents that search the web, read sources, draft a report and critique the result.

[Setup](#setup) · [Tests](tests/) · [Architecture](architecture.md) · [Agent roles](docs/agents.md)

```mermaid
flowchart LR
    A["Question"] --> B["Web search"] --> C["Source notes"] --> D["Draft report"] --> E["Critique"]
```

**Example research brief** · How does Python’s asyncio event loop schedule work? The [evaluation suite](eval/run_eval.py) checks for a summary, findings and references. Follow the [pipeline](pipeline.py) to see how the draft reaches the critic.

## Tech Stack

### Backend

* Python

### APIs

* SerpAPI
* Groq API

### Libraries

* requests
* BeautifulSoup4
* dotenv
* langchain-groq

---

## Setup

### 1. Clone & Set Up Environment

```bash
git clone https://github.com/ApurvSharma05/AgentForge.git
cd AgentForge
python -m venv venv
venv\Scripts\activate       # Windows
# or: source venv/bin/activate  # macOS / Linux
```

### 2. Install Dependencies

You can install either the curated minimal dependencies or the full locked environment:

```bash
# Curated lightweight installation (recommended):
pip install -r requirements_minimal.txt

# Or full locked dependencies:
pip install -r requirements.txt
```

### 3. Configure API Keys

Copy `.env.example` to `.env` and fill in your API keys:

```bash
cp .env.example .env
```

```env
SERP_API_KEY=your_serpapi_key_here
GROQ_API_KEY=your_groq_api_key_here
LOG_LEVEL=INFO
SEARCH_TIMEOUT=15
SEARCH_MAX_RESULTS=10
```

---

## Running AgentForge

### Option A: Interactive Streamlit Web UI

```bash
streamlit run app.py
```
Open [http://localhost:8501](http://localhost:8501) in your browser. Configure search depth, execute research queries, view real-time progress, read structured reports and 1-10 critique scores, and download results in Markdown or JSON format.

### Option B: FastAPI REST Serving Layer

AgentForge can be run as a headless REST microservice:

```bash
uvicorn api:app --reload --port 8000
```
Interactive Swagger documentation is auto-generated at [http://localhost:8000/docs](http://localhost:8000/docs).

- `GET /health`: Health check and system readiness
- `POST /research`: Execute research pipeline programmatically with request payload `{"topic": "...", "num_results": 5, "max_pages": 3}`. Returns HTTP 200 with `success=true` on a full run; `success=false` with `critique_failed=true` (report still returned) if only the critique failed; HTTP 502 if no report could be produced.

### Option C: Docker Container

Build and run the lightweight container (injecting API keys at runtime):

```bash
docker build -t agentforge .
docker run -p 8501:8501 -e SERP_API_KEY="your_key" -e GROQ_API_KEY="your_key" agentforge
```

---

## Testing & Quality Evaluation

### Automated Test Suite (pytest)

The project includes an executable 30-test suite covering all agents, edge cases, tenacity exponential retries, and API endpoints with mocked network calls:

```bash
pytest tests/ -v
```

### Reproducible Quality Evaluation (Eval Suite)

The evaluation suite benchmarks report quality against golden topics, verifying minimum length, section coverage, and critique scores:

```bash
# Run via pytest:
pytest eval/run_eval.py -v

# Or run the benchmark script directly (requires live keys):
python eval/run_eval.py
```

---

## Limitations

- **JavaScript Rendering**: Web scraping relies on BeautifulSoup and `requests`. Heavy Single-Page Applications (SPAs) built with React/Vue that render content purely via client-side JavaScript will yield minimal text.
- **Search Dependency**: Research report quality depends on Google search results indexed and retrieved via SerpAPI.
- **Hallucination Risk**: While multi-page grounding and critique significantly reduce hallucinations, LLMs can occasionally generate statements not strictly present in source texts.
- **API Rate Limits**: Subject to external rate limits from SerpAPI and Groq depending on your subscription tier.

---

## Contribution

Contributions are welcome.

### How To Contribute

1. Fork the repository
2. Create a new branch
3. Make your changes
4. Commit updates
5. Open a pull request

---

## License

MIT License

[Engineering review](docs/PROJECT_REVIEW.md)
