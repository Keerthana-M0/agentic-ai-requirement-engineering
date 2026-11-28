# 🤖 Agentic Requirements & SDLC Advisor

An AI-powered, multi-agent system that transforms a plain-English software idea into structured software requirements and recommends an appropriate Software Development Life Cycle (SDLC) model. The system uses **Google Gemini**, **Retrieval-Augmented Generation (RAG)**, and a local vector index to ground analysis in domain-specific knowledge.

> Built as a CS305 Agentic AI course project.

## ✨ Features

- **Scenario analysis:** Submit a software system, module, or feature description in natural language.
- **Clarification Agent:** Detects missing information and can ask up to four targeted questions. Users can answer or continue with assumptions.
- **Requirements Agent:** Produces functional requirements, non-functional requirements, and assumptions in structured output.
- **SDLC Selection Agent:** Evaluates eight SDLC models, assigns fit scores, recommends a model, explains the recommendation, and outlines a project-specific workflow.
- **Domain-aware RAG:** Retrieves relevant knowledge from a selected domain knowledge base and injects it into agent context.
- **Transparent retrieval:** The Streamlit UI exposes retrieved knowledge chunks, their source, and relevance score.
- **Interactive Streamlit interface:** Configure API key and model, choose domain, build/rebuild an index, analyze a scenario, answer clarification questions, and restart the flow.
- **CLI support:** Run the pipeline and build domain indexes from the command line without the UI.
- **Extensible knowledge base:** Add Markdown or text files for additional domains.

## 🧠 System Architecture

```mermaid
flowchart TD
    A[User Scenario] --> B[RAG Retrieval]
    B --> C[Agent 0: Clarification Agent]
    C -->|Sufficient details or Q&A| D[Agent 1: Requirements Agent]
    D --> E[Functional Requirements]
    D --> F[Non-Functional Requirements]
    D --> G[Assumptions]
    E --> H[Agent 2: SDLC Selection Agent]
    F --> H
    G --> H
    H --> I[SDLC Fit Scores]
    H --> J[Recommended SDLC + Rationale]
    H --> K[Project Workflow]
```

An **Orchestrator** coordinates the agents and manages the pipeline. Each agent has a distinct role and prompt.

### Agent Workflow

| Agent | Responsibility | Output |
|---|---|---|
| Agent 0 — Clarification Agent | Checks whether the scenario is sufficiently detailed; identifies gaps | Clarification reasoning and up to 4 questions |
| Agent 1 — Requirements Agent | Converts the scenario and clarification answers into requirements | Functional requirements, non-functional requirements, assumptions |
| Agent 2 — SDLC Selection Agent | Evaluates SDLC approaches against the project context | Model fit scores, recommendation, justification, workflow sketch |

### SDLC Models Evaluated

The SDLC Selection Agent compares:

1. Waterfall
2. Iterative Waterfall
3. V-Shaped Model
4. Prototyping Model
5. Rapid Application Development (RAD)
6. Incremental / Iterative Model
7. Spiral Model
8. Agile Model

## 🔎 Retrieval-Augmented Generation (RAG)

The project uses RAG to provide domain-specific context to the agents.

1. Domain knowledge files are split into paragraph-level chunks and tagged with their source/section.
2. The chunks are embedded using Google's `gemini-embedding-001` embedding model.
3. Embeddings are cached locally in JSON files under `knowledge_base/_indices/`.
4. The submitted scenario is embedded and compared against the stored vectors using **cosine similarity**.
5. The top 5 relevant chunks are retrieved and added to the agents' context.
6. The UI displays the retrieved knowledge and relevance scores for transparency.

The project does not fine-tune or train a model. It calls a hosted Google Gemini model through the REST API. The vector index is local; no external vector database is required.

### Available Knowledge Domains

- **Banking** — banking regulations and practices, including lending, KYC/AML, PCI-related context, security, core banking, risk, and digital banking.
- **Online Payments** — payment workflows, provider integrations, security and PCI DSS context, fraud, refunds, settlement, and reliability.

Additional domains can be added by creating Markdown or text knowledge-base files. Build an index for the new domain before using it with RAG.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Application and agent implementation |
| Streamlit | Interactive web UI |
| Google Gemini API | LLM-powered agent reasoning and generation |
| Gemini Embeddings (`gemini-embedding-001`) | Domain knowledge embeddings |
| NumPy | Local vector operations and cosine similarity |
| Requests | Gemini REST API calls |
| JSON | Local storage of cached chunks and embedding indexes |
| Markdown / Text | Domain knowledge sources |

## 📁 Project Structure

```text
agentic-ai-requirement-engineering/
└── SDLC_AGENT/
    ├── app.py                         # Streamlit application and UI workflow
    ├── agents.py                      # Agent prompts, agent classes, orchestrator, Gemini API calls
    ├── rag.py                          # Knowledge chunking, embedding, indexing, retrieval
    ├── run_cli.py                      # Command-line pipeline and index builder
    ├── requirements.txt                # Python dependencies
    ├── README.md                        # Project documentation
    └── knowledge_base/
        ├── banking.md                   # Banking domain knowledge
        ├── online_payments.md            # Online payments domain knowledge
        └── _indices/
            ├── banking.*.json            # Cached vector index
            └── online_payments.*.json     # Cached vector index
```

## ⚙️ Installation & Setup

### Prerequisites

- Python 3.10+ (a recent Python version is recommended)
- Internet connection for Gemini API calls
- Google Gemini API key

### 1. Clone the repository

```bash
git clone https://github.com/Keerthana-M0/agentic-ai-requirement-engineering.git
cd agentic-ai-requirement-engineering/SDLC_AGENT
```

### 2. Create and activate a virtual environment (recommended)

**Windows PowerShell:**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Get a Gemini API key

Create an API key in [Google AI Studio](https://aistudio.google.com/apikey).

You can enter the key directly in the application's sidebar, or set it as an environment variable.

**Windows PowerShell:**

```powershell
$env:GEMINI_API_KEY="YOUR_API_KEY"
```

**Linux / macOS:**

```bash
export GEMINI_API_KEY="YOUR_API_KEY"
```

## 🚀 Run the Application

From the `SDLC_AGENT` directory:

```bash
python -m streamlit run app.py
```

Streamlit will display a local URL in the terminal (usually `http://localhost:8501`). Open it in your browser.

### Using the Application

1. Enter your Gemini API key in the sidebar (or use the environment variable).
2. Select the Gemini model you want to use.
3. Choose a domain under **Domain Knowledge (RAG)**, or select general-purpose mode.
4. If the selected domain's index is not ready, click **Build index**. This is typically a one-time operation per domain; rebuild after changing its knowledge files.
5. Enter a project scenario or choose an example.
6. Click **Analyse scenario**.
7. If the Clarification Agent identifies missing details, answer the questions or skip and proceed with assumptions.
8. Review the generated requirements and SDLC recommendation.
9. Inspect the retrieved knowledge panel to see the context used by the agents.

## 💻 Command-Line Usage

The CLI can run the pipeline without Streamlit.

Set the API key first:

**PowerShell:**

```powershell
$env:GEMINI_API_KEY="YOUR_API_KEY"
```

### Build a domain index

```bash
python run_cli.py --domain banking --build-index ""
python run_cli.py --domain online_payments --build-index ""
```

### Analyze a scenario using RAG

```bash
python run_cli.py --domain banking "A digital bank wants a loan origination module that allows customers to apply for personal loans, assesses creditworthiness, and supports approval decisions with audit trails."
```

```bash
python run_cli.py --domain online_payments "An online marketplace needs a checkout system supporting secure payments, refunds, fraud checks, and settlement tracking."
```

### Analyze without RAG

```bash
python run_cli.py "Describe your software project scenario here."
```

The CLI uses `GEMINI_MODEL` if set; otherwise it uses the default model configured in `agents.py`.

## ⚙️ Model Configuration

The default model is configured in `agents.py` (`DEFAULT_MODEL`). The Streamlit sidebar allows you to enter a model name available to your Gemini API key.

If a model is unavailable or has been retired, choose a supported model from your Google AI Studio account or check the models available to your API key.

## 🧩 Adding a New Domain

1. Add a domain knowledge file in `knowledge_base/`, such as `healthcare.md` or `ecommerce.md`.
2. Organize the file using Markdown section headings (`##`) and clear paragraphs.
3. Launch the Streamlit app.
4. Select the new domain from the domain selector.
5. Click **Build index**.
6. Use the domain when analyzing scenarios.

The domain selector discovers Markdown/text files and domain folders in the knowledge base.

## 🧯 Troubleshooting

| Issue | Possible cause | Suggested fix |
|---|---|---|
| Gemini API model returns `404` | Model name unavailable or retired | Choose a model supported by your API key |
| `429` or `503` API errors | Rate limit or temporary service overload | Retry after a short wait; the application includes retry handling |
| Read timeout | Gemini API response is slow | Retry the analysis |
| Streamlit launcher blocked on Windows | Windows application-control restriction | Run with `python -m streamlit run app.py` |
| Port binding error / `WinError 10013` | Port is blocked or reserved | Try `python -m streamlit run app.py --server.address 127.0.0.1 --server.port 3000` |
| Domain index missing | Index has not been built | Select the domain and click **Build index** in the sidebar, or use the CLI index command |
| API key not detected in CLI | Environment variable not set | Set `GEMINI_API_KEY` in the terminal session |

## ⚠️ Limitations

- Domain knowledge is a curated, relatively small set of public summaries; it is not legal, regulatory, or compliance advice.
- Agent outputs may vary between runs because LLM generation is non-deterministic.
- The system depends on the Gemini API, so network availability, quota, rate limits, and model availability can affect it.
- The current implementation covers clarification, requirements generation, and SDLC selection; it does not implement every agent in a full requirements-engineering pipeline.
- No formal quantitative evaluation of requirement quality or RAG performance is included yet.

## 🔮 Future Enhancements

- Add human approval and editing of generated requirements before finalization.
- Add a Conflict Detection Agent to identify inconsistent requirements.
- Expand domain knowledge bases (e.g., healthcare, e-commerce, education, logistics).
- Explore a dedicated vector database for larger knowledge bases.
- Export requirements and SDLC reports to Markdown, PDF, or other formats.
- Evaluate requirement quality and compare outputs with and without RAG.
- Extend the pipeline with additional agents for classification, risk, compliance, security, validation, and documentation.

## 👩‍💻 Contributors

Developed as a CS305 Agentic AI course project.

## 📄 License

See the repository's license file, if one is provided.
