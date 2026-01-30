# AniMind - AI Anime Recommendation System

An AI-powered anime recommendation system using RAG (Retrieval-Augmented Generation) with LangChain, ChromaDB, and Groq LLM.

## Features

- **Semantic Search**: Find anime based on natural language preferences
- **AI-Powered Recommendations**: Get personalized anime suggestions with plot summaries
- **RAG Architecture**: Combines vector search with LLM for accurate responses
- **Streamlit UI**: Clean, user-friendly web interface

## Tech Stack

| Technology | Purpose |
|------------|---------|
| **Streamlit** | Web Interface |
| **LangChain** | LLM Orchestration |
| **ChromaDB** | Vector Database |
| **HuggingFace** | Embeddings (all-MiniLM-L6-v2) |
| **Groq API** | LLM Inference (Llama 3.1) |

## Project Structure

```
AniMind-LLMOps/
├── app/
│   └── app.py              # Streamlit frontend
├── pipeline/
│   ├── pipeline.py         # Main recommendation pipeline
│   └── build_pipeline.py   # Vector store builder
├── src/
│   ├── data_loader.py      # CSV data processing
│   ├── vector_store.py     # ChromaDB operations
│   ├── recommender.py      # LangChain QA chain
│   └── prompt_template.py  # LLM prompt
├── config/
│   └── config.py           # API keys & settings
├── utils/
│   ├── logger.py           # Logging utility
│   └── custom_exception.py # Error handling
├── data/                   # Anime CSV files
├── chroma_db/              # Vector database
├── Dockerfile              # Docker deployment
└── requirements.txt        # Dependencies
```

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/sanjaypatel2889/AniMind-LLMOps.git
   cd AniMind-LLMOps
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   pip install -e .
   ```

3. **Set up environment variables**
   ```bash
   # Create .env file
   echo "GROQ_API_KEY=your_groq_api_key_here" > .env
   ```
   Get your free API key from [Groq Console](https://console.groq.com/keys)

4. **Run the application**
   ```bash
   streamlit run app/app.py
   ```

## Usage

1. Open the app in your browser (http://localhost:8501)
2. Enter your anime preferences (e.g., "romantic comedy with school setting")
3. Get AI-powered recommendations with plot summaries

## How It Works

```
User Query → Vector Search (ChromaDB) → Context Retrieval → LLM (Groq) → Recommendations
```

1. **Vector Search**: Finds semantically similar anime from the database
2. **Context Augmentation**: Relevant anime info is added to the prompt
3. **LLM Generation**: Groq's Llama 3.1 generates personalized recommendations

## Docker Deployment

```bash
docker build -t animind .
docker run -p 8501:8501 -e GROQ_API_KEY=your_key animind
```

## License

MIT License

## Credits

Original project by [Tharun Ravula](https://github.com/RavulaTharun)
