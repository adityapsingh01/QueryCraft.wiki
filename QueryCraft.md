# QueryCraft

## 🏠 Home / Project Overview

### What is QueryCraft?
QueryCraft is a production-ready, open-source web application that enables users to interact with their databases using natural language. Built with modern AI technologies, it transforms plain English questions into accurate SQL queries, executes them against connected databases, and returns results in an intuitive interface.

### Why Was QueryCraft Built?
In today's data-driven world, professionals across industries often need to extract insights from databases but may lack SQL expertise. QueryCraft bridges this gap by:
- **Democratizing data access**: Allowing anyone to query databases without technical SQL knowledge
- **Accelerating analysis**: Reducing time spent on writing and debugging SQL queries
- **Enhancing productivity**: Enabling rapid prototyping and exploratory data analysis
- **Providing transparency**: Showing generated SQL queries for learning and verification
- **Supporting flexibility**: Handling custom data uploads for on-the-fly analysis

QueryCraft empowers business analysts, product managers, researchers, and developers to focus on interpreting results rather than wrestling with query syntax.

---

## ⚙️ Architecture & Workflow

### System Architecture
QueryCraft follows a modular, layered architecture separating concerns between the user interface, agent logic, and data storage:

```
┌─────────────────┐    ┌──────────────────┐    ┌────────────────┐
│   Streamlit UI  │◄──►│   LangChain Agent│◄──►│  SQLite DB     │
│  (Frontend)     │    │  (AI Reasoning)  │    │  (Storage)     │
└─────────────────┘    └──────────────────┘    └────────────────┘
                                   ▲
                                   │
                        ┌──────────────────┐
                        │   File Ingestor  │
                        │  (CSV/Excel)     │
                        └──────────────────┘
```

### Step-by-Step Workflow

#### 1. Initialization & Configuration
- User provides Groq API key via the sidebar
- System initializes the LangChain SQL agent with ChatGroq LLM
- Database connection established to `ecommerce.db` (SQLite)
- Optional: LangSmith tracing configured for monitoring

#### 2. Data Ingestion (Optional)
- User uploads CSV or Excel file through the interface
- File is temporarily stored and processed with Pandas
- Data is ingested into a new table in the SQLite database
- Table name can be customized by the user
- Temporary file is cleaned up after ingestion

#### 3. Query Processing Pipeline
When a user submits a natural language question:
1. **Input Reception**: Question captured via Streamlit chat input
2. **Agent Invocation**: LangChain agent receives the input
3. **SQL Generation**: 
   - ChatGroq LLM analyzes the question and database schema
   - Generates a syntactically correct SQL query using few-shot prompting
   - Query is validated for safety and correctness
4. **Query Execution**: 
   - Generated SQL executed against the SQLite database
   - Results fetched and formatted
5. **Response Formatting**: 
   - Agent constructs natural language answer
   - Includes original SQL query for transparency
   - Intermediate reasoning steps available for debugging
6. **Display**: 
   - Results shown in Streamlit chat interface
   - SQL query displayed in expandable code block
   - Conversation history maintained in session state

#### 4. Error Handling & Logging
- All operations wrapped in try-catch blocks
- User-friendly error messages displayed in UI
- Detailed logs written to `agent.log` with timestamps and levels
- Graceful degradation for invalid inputs, connection issues, or query errors

#### 5. Monitoring & Observability (Optional)
- When configured, LangSmith captures:
  - Full execution traces with tool calls
  - Token usage and cost metrics
  - Query execution timing
  - Generated SQL queries
  - Error messages and retry patterns

---

## 🛠️ Tech Stack Breakdown

### Core Technologies & Rationale

| Technology | Purpose | Why Chosen |
|------------|---------|------------|
| **Streamlit** | Web UI Framework | Rapid development of interactive data apps; minimal frontend code; built-in widgets for file upload and chat; hot reloading for development |
| **LangChain** | AI Orchestration | Standardized interface for LLMs; built-in SQL agent toolkit; memory management; easy swapping of LLM providers |
| **ChatGroq (Mixtral 8x7b)** | Large Language Model | Fast inference speeds; strong reasoning capabilities; cost-effective; open weights model; handles SQL generation well |
| **SQLite** | Database Engine | Zero-configuration; serverless; ACID compliant; ideal for prototyping and small-medium datasets; portable single-file storage |
| **Pandas** | Data Manipulation | Efficient CSV/Excel parsing; powerful DataFrame operations; seamless SQL integration via `to_sql()` |
| **Python 3.11+** | Programming Language | Latest performance improvements; excellent ecosystem for data and AI; type hints support; async capabilities |
| **LangSmith** (Optional) | Monitoring & Debugging | End-to-end tracing of LLM operations; cost tracking; prompt engineering tools; seamless LangChain integration |

### Design Decisions
- **Modularity**: Separated concerns into `app.py` (UI), `agent.py` (AI logic), `database.py` (data layer) for maintainability
- **Extensibility**: Clean interfaces allow swapping components (e.g., different LLMs, databases)
- **Security**: Parameterized queries prevent SQL injection; API keys managed via environment variables
- **User Experience**: Transparent SQL display builds trust; chat interface feels familiar; file upload enables ad-hoc analysis
- **Production Readiness**: Comprehensive logging, error handling, and optional tracing for debugging

---

## 🚀 Setup & Installation Guide

### Prerequisites
- **Python 3.11 or higher** (tested with 3.11)
- **GROQ API key** - [Get one free at Groq Console](https://console.groq.com/)
- **Git** - For cloning the repository
- **(Optional) LangSmith API key** - For tracing [sign up here](https://smith.langchain.com/)

### Installation Steps

#### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/text-to-sql-agent.git
cd text-to-sql-agent
```

#### 2. Set Up Virtual Environment
We recommend using `uv` for fast package management, but standard `venv` works too.

**Using uv (recommended):**
```bash
uv venv --python 3.11
# Activate the environment
source .venv/bin/activate  # Linux/macOS
# OR
.venv\Scripts\activate     # Windows
```

**Using standard venv:**
```bash
python -m venv .venv
source .venv/bin/activate  # Linux/macOS
# OR
.venv\Scripts\activate     # Windows
```

#### 3. Install Dependencies
```bash
# Using uv (recommended)
uv pip install -e .

# Or using pip
pip install -e .
```

#### 4. Configure Environment Variables
```bash
# Copy the example environment file
cp .env.example .env

# Edit .env and add your API keys
# Required:
GROQ_API_KEY=your_groq_api_key_here

# Optional for LangSmith tracing:
LANGCHAIN_TRACING_V2=true
LANGSMITH_ENDPOINT=https://api.smith.langchain.com
LANGCHAIN_API_KEY=your_langsmith_api_key_here
LANGCHAIN_PROJECT=text2sql-agent
```

#### 5. Initialize the Database
The database (`ecommerce.db`) will be automatically created with sample tables when the application first runs if it doesn't exist.

#### 6. Run the Application
```bash
streamlit run main_code/app.py
```

Open your browser to `http://localhost:8501` to access QueryCraft.

### Alternative: Command Line Interface
QueryCraft also provides a CLI for quick queries:
```bash
# Basic query
uv run python main_code/agent.py "How many customers are there?"

# With file upload
uv run python main_code/agent.py "What is the average purchase amount?" --file path/to/data.csv
```

### Troubleshooting
- **"Agent not initialized"**: Ensure you've entered a valid Groq API key in the sidebar
- **Database errors**: Check that `ecommerce.db` is readable/writable in the application directory
- **File upload issues**: Verify file format (CSV/XLSX) and size limitations
- **Slow responses**: First query may take longer as the LLM loads; subsequent queries are faster
- **For detailed logs**: Check `agent.log` in the project root

---

## 🗺️ Roadmap & Future Scope

### Planned Enhancements

#### Near Term (Next 2-3 Months)
- **Multi-Database Support**: 
  - Extend beyond SQLite to PostgreSQL, MySQL, and SQL Server
  - Database connection manager with credential storage
- **Advanced Visualizations**:
  - Automatic chart generation from query results (bar, line, pie charts)
  - Interactive plots with Plotly/Streamlit native charting
  - Dashboard customization options
- **Query Optimization**:
  - Query performance analysis and suggestions
  - Index recommendation engine
  - Execution plan visualization

#### Mid Term (3-6 Months)
- **Collaboration Features**:
  - Saved query library with sharing capabilities
  - Commenting and annotation on results
  - Export to CSV/Excel/PDF formats
- **Enhanced AI Capabilities**:
  - Multi-step reasoning for complex analytical queries
  - Schema-aware query refinement based on past interactions
  - Natural language follow-up questions on results
- **Security & Governance**:
  - Role-based access control (RBAC)
  - Query auditing and compliance logging
  - Data masking for sensitive columns

#### Long Term (6+ Months)
- **Enterprise Features**:
  - LDAP/SAML authentication integration
  - REST API for programmatic access
  - Docker/Kubernetes deployment manifests
  - Horizontal scaling capabilities
- **Advanced Analytics**:
  - Built-in statistical functions (correlation, regression, forecasting)
  - Machine learning model integration for predictive queries
  - Natural language to ML pipeline generation
- **Expanded Data Sources**:
  - NoSQL database support (MongoDB, Cassandra)
  - API endpoints as virtual tables
  - Cloud storage integration (S3, Google Cloud Storage)

### Vision
QueryCraft aims to evolve from a simple text-to-SQL tool into a comprehensive AI-powered data assistant that handles the entire analytics workflow: from data ingestion and exploration to visualization and insight generation—all through natural language interaction.

---

## 📚 Additional Resources
- **Project Repository**: [github.com/yourusername/text-to-sql-agent](https://github.com/yourusername/text-to-sql-agent)
- **Issue Tracker**: Report bugs and request features
- **Discussions**: Ask questions, share use cases, and collaborate
- **License**: MIT License - see [LICENSE](LICENSE) file for details

---
*Last updated: September 2026*
*QueryCraft - Empowering data access through natural language*