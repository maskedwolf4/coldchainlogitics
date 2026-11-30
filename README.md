# Cold Chain Logistics AI Assistant

A Streamlit-based incident control assistant for cold-chain logistics. It combines a LangGraph agent with SQL fleet telemetry, live corridor weather, and Pinecone-indexed compliance SOPs to help users investigate temperature anomalies, assess route risks, and recommend action plans.

## Features

- Chat with fleet telemetry through a read-only SQL view
- Check live corridor conditions from route coordinates
- Search indexed cold-chain SOP documents with local or OpenAI embeddings
- Display structured incident summaries and required actions
- Review agent execution logs in an admin-only dashboard

## Prerequisites

- Python 3.12
- Microsoft SQL Server, reachable from the application
- Microsoft ODBC Driver 18 for SQL Server
- A Pinecone API key
- Optional: Ollama with `qwen2.5:7b`, or OpenAI/DeepSeek API credentials

## Setup

1. Create a virtual environment and install dependencies:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

2. Create a `.env` file in the project root:

```env
Agent_llm=OLLAMA
Embeddings_model=LOCAL
Local_Embedding_Model=BAAI/bge-m3
PINECONE_API_KEY=your-pinecone-key

SQL_SERVER_HOST=localhost
SQL_SERVER_PORT=1433
SQL_AGENT_USER=USR_FDE_RO
SQL_AGENT_PASSWORD=AgentPassword2026!
SQL_ADMIN_USER=sa
SQL_ADMIN_PASSWORD=your-admin-password

# Required only when using a cloud provider
OPENAI_API_KEY=your-openai-key
DEEPSEEK_API_KEY=your-deepseek-key
```

Set `Agent_llm=OPENAI` or `Agent_llm=DEEPSEEK` to use a cloud model. Set `Embeddings_model=OPENAI` to use OpenAI embeddings instead of the local Hugging Face model.

3. If using the local Ollama model, install it and start Ollama:

```bash
ollama pull qwen2.5:7b
ollama serve
```

4. Prepare SQL Server:

- Load `data/raw/dynamic_supply_chain_logistics_dataset.csv` with:

```bash
python scripts/ingest_legacy_data.py
```

- Run `scripts/setup_security_and_view.sql` in SQL Server to create the semantic view and read-only agent login.

5. Index the SOP documents in Pinecone:

```bash
python scripts/ingest_sop_pinecone.py
```

## Run the Application

```bash
streamlit run src/ui.py
```

Open the URL displayed by Streamlit (normally `http://localhost:8501`).

To run the agent in a terminal instead:

```bash
python src/orchestrator.py
```

## Project Structure

- `src/ui.py` - Streamlit dispatch and audit interface
- `src/orchestrator.py` - LangGraph agent orchestration
- `src/agent_tools.py` - SQL, weather, and SOP-search tools
- `scripts/` - Database setup and data/SOP ingestion scripts
- `data/policy/` - Compliance and incident SOP documents
- `data/raw/` - Source fleet telemetry dataset
