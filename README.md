# HCCDA-AI - Final NAVTTC Lab 2: Campus Mart AI Assistant

An AI customer assistant for **Campus Mart** combining **RAG** (`search_policy` over `data/store_policy.txt`) and **MCP** (`check_stock` via FastMCP in `stock_server.py`).

## Student Details

- **Class:** Morning B Class
- **Name:** [ENTER YOUR FULL NAME]
- **Roll Number:** [ENTER YOUR ROLL NUMBER]

## Project Structure

```text
supermarket_agent/
├── agent.py              # RAG pipeline, LangChain agent, MCP client, and 5 test questions
├── stock_server.py       # FastMCP server exposing the check_stock tool
├── data/
│   └── store_policy.txt  # Campus Mart store policy document (do not modify)
├── screenshots/          # Capture screenshots (01.png, 02.png, ...) of outputs here
├── .gitignore            # Excludes .env, virtual environments, and Python cache files
├── README.txt            # Original lab starter instructions
└── README.md             # Project documentation
```

## Setup

1. Install dependencies:
   ```bash
   pip install "langchain[mcp]" langchain-text-splitters fastmcp langchain-ollama langchain-google-genai numpy python-dotenv
   ```

2. Configure model provider (choose **one**):
   - **Option A — Ollama (local):**
     ```bash
     ollama pull nomic-embed-text
     ollama pull qwen3.5:4b
     ```
   - **Option B — Google Gemini (cloud):**
     Create a `.env` file in `supermarket_agent/` (already ignored by `.gitignore`) and add your key:
     ```env
     GOOGLE_API_KEY=your_api_key_here
     ```
     When `GOOGLE_API_KEY` (or `GEMINI_API_KEY`) is set, `agent.py` automatically uses `google_genai` (`gemini-3.5-flash-lite` and `gemini-embedding-001`).

## How to Run

Run all commands from inside the `supermarket_agent/` directory:

```bash
cd supermarket_agent
```

### 1. Test the MCP Stock Server (`stock_server.py`)

Verify the FastMCP server starts cleanly (press `Ctrl+C` to stop after confirming the FastMCP banner):

```bash
python stock_server.py
```

### 2. Run the Campus Mart Agent (`agent.py`)

Run the full RAG + MCP agent across the 5 verification questions:

```bash
python agent.py
```

## Expected Test Behavior

1. **Opened packet of biscuits return** -> Uses `['search_policy']` (opened food items cannot be returned).
2. **Rice stock and price** -> Uses `['check_stock']` (`in_stock: False`, `quantity: 0`, `price_rs: 1650`).
3. **Rs. 2,500 order home delivery** -> Uses `['search_policy']` (not free; Rs. 150 fee below Rs. 3,000).
4. **Milk availability & JazzCash payment** -> Uses both `['check_stock', 'search_policy']`.
5. **Owner of Campus Mart** -> Uses `none` and replies exactly: `I don't know. Please ask at the customer counter.`
