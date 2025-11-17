# 🎬 Movie & TV Series RAG Chatbot

An intelligent chatbot that combines local database search with web research to answer questions about movies and TV series. Built with CrewAI, LangChain, and FAISS vector stores.

## 🌟 Features

- **Dual Data Source**: Searches both local movie/TV databases and the web for comprehensive answers
- **Smart Agent System**: Three specialized AI agents work together:
  - **Database Specialist**: Searches internal movie/TV databases for titles and descriptions
  - **Web Researcher**: Handles actor queries, cast information, and filmographies
  - **Content Analyst**: Synthesizes information from both sources
- **Vector Search**: Uses FAISS for efficient semantic search across 10,000+ titles
- **Actor Intelligence**: Automatically detects actor-related queries and routes to web search
- **Multilingual Support**: Handles queries in English and Indonesian

## 🏗️ Architecture

```
User Query
    ↓
CrewAI Orchestrator
    ↓
┌─────────────────┬──────────────────┬──────────────────┐
│ Database Agent  │  Web Agent       │  Analyst Agent   │
│ (FAISS Search)  │  (Serper API)    │  (Synthesizer)   │
└─────────────────┴──────────────────┴──────────────────┘
    ↓
Final Answer
```

## 📋 Prerequisites

- Python 3.8+
- Google Colab (recommended) or local Jupyter environment
- API Keys:
  - OpenAI API Key
  - Serper API Key (for web search)
  - Kaggle API credentials (for dataset download)

## 🚀 Installation

### 1. Clone or Download

```bash
git clone <repository-url>
cd finpro
```

### 2. Install Dependencies

```bash
pip install crewai crewai-tools langchain langchain-community langchain-openai faiss-cpu pandas beautifulsoup4 kaggle
```

### 3. Configure API Keys

**For Google Colab:**
Add these secrets in Colab's Secrets panel:

- `OPENAI_API_KEY`
- `SERPER_API_KEY`
- `KAGGLE_USERNAME`
- `KAGGLE_KEY`

**For Local Environment:**
Create a `.env` file:

```env
OPENAI_API_KEY=your_openai_key
SERPER_API_KEY=your_serper_key
KAGGLE_USERNAME=your_kaggle_username
KAGGLE_KEY=your_kaggle_key
```

## 📊 Data Sources

The chatbot uses two Kaggle datasets:

1. **TV Shows**: [10,000 Popular TV Shows Dataset (TMDB)](https://www.kaggle.com/datasets/riteshswami08/10000-popular-tv-shows-dataset-tmdb)
2. **Movies**: [1,500 Latest Movies Dataset 2025](https://www.kaggle.com/datasets/praveensoni06/1500-latest-movies-datasets-2025)

Datasets are automatically downloaded and processed on first run.

## 💻 Usage

### Running in Google Colab

1. Upload `Chatbot_RAG_MovieSeries.ipynb` to Google Colab
2. Configure secrets in Colab
3. Run all cells sequentially
4. Interact with the chatbot in the final cell

### Example Queries

```python
# Movie information
"Tell me about Inception"
"Ceritakan tentang film Parasite"

# Actor queries
"Who are the main actors in Wednesday?"
"Siapa pemain utama dalam The Godfather?"

# Filmography
"What other films has Tom Hanks been in?"
"Film apa saja yang dibintangi Leonardo DiCaprio?"

# Recommendations
"Recommend some action movies"
"Rekomendasikan film horror terbaik"

# Why questions
"Why is The Shawshank Redemption considered good?"
"Mengapa Inception bagus?"
```

## 🔧 How It Works

### 1. Data Ingestion

- Downloads datasets from Kaggle
- Preprocesses and cleans movie/TV metadata
- Creates vector embeddings using OpenAI's text-embedding-3-small
- Stores in FAISS vector databases (separate for movies and TV)

### 2. Query Processing

```python
User: "Who plays in Wednesday and what other films?"
  ↓
Database Agent: "No actor data in database"
  ↓
Web Agent: Searches "Wednesday Netflix cast" + "Jenna Ortega filmography"
  ↓
Analyst: Combines results → "Jenna Ortega plays Wednesday. Other films: X, Scream, etc."
```

### 3. Agent Collaboration

- **Sequential Processing**: Each agent builds on previous results
- **Smart Routing**: Actor queries automatically use web search
- **Context Awareness**: Understands follow-up questions

## 🛠️ Technical Stack

- **LLM**: OpenAI GPT-4o-mini
- **Embeddings**: OpenAI text-embedding-3-small
- **Vector Store**: FAISS
- **Framework**: CrewAI for multi-agent orchestration
- **Web Search**: Serper API
- **Data Processing**: Pandas, LangChain

## ⚙️ Configuration

### Customizing Agents

Edit the `define_agents()` function to modify:

- Agent roles and goals
- Search strategies
- Temperature settings
- Max iterations

### Adjusting Search Parameters

```python
# Vector search results
search_kwargs={'k': 5}  # Number of results

# Text chunking
chunk_size=1000
chunk_overlap=200

# LLM temperature
temperature=0.7
```

## 📝 Project Structure

```
finpro/
├── Chatbot_RAG_MovieSeries.ipynb  # Main notebook
├── README.md                      # This file
├── .env                          # API keys (local only)
└── .github/                      # GitHub configuration
```

## 🐛 Troubleshooting

### "No actor data in database"

- This is expected! The local database only has titles/descriptions
- The web agent will handle actor queries automatically

### FAISS vector store creation failed

- Check that datasets downloaded successfully
- Ensure OpenAI API key is valid
- Verify sufficient memory (datasets are large)

### Slow responses

- First query may be slow due to model initialization
- Subsequent queries are faster
- Consider reducing search result count (`k` parameter)

## 🎯 Limitations

- **No Cast Data in Database**: Actor information relies entirely on web search
- **Dataset Scope**: Limited to movies/TV shows in the Kaggle datasets
- **API Costs**: Requires paid OpenAI and Serper API access
- **Language**: Best performance with English and Indonesian queries

## 🔮 Future Improvements

- [ ] Add more data sources (IMDb, Rotten Tomatoes)
- [ ] Include cast/actor information in vector database
- [ ] Support for images and trailers
- [ ] Conversation memory for multi-turn dialogues
- [ ] Streaming responses for better UX
- [ ] Local LLM support (Ollama, LM Studio)

## 📄 License

This project is open source and available for educational purposes.

## 🤝 Contributing

Contributions welcome! Please feel free to submit issues or pull requests.

## 📧 Contact

For questions or support, please open an issue in the repository.

---

Built with ❤️ using CrewAI and LangChain

#
#
