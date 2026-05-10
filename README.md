# ResearchMind · AI Research Agent

ResearchMind is a multi-agent AI research system built with LangChain, Streamlit, and Mistral. It coordinates specialized AI agents (Search, Reader, Writer, and Critic) to gather, analyze, and synthesize deep research reports on any given topic.

## Features
- **Search Agent:** Gathers recent and relevant web information using Tavily.
- **Reader Agent:** Scrapes and extracts detailed content from targeted URLs.
- **Writer Chain:** Drafts comprehensive, structured research reports.
- **Critic Chain:** Reviews and scores the report, providing constructive feedback.
- **Modern UI:** A sleek, responsive web interface built with Streamlit.

## Tech Stack
- **Framework:** Streamlit
- **AI/LLM Engine:** LangChain & Mistral (`mistral-large-latest`)
- **Search API:** Tavily
- **Web Scraping:** BeautifulSoup & Requests

## Getting Started

### Prerequisites
- Python 3.10+
- [Mistral API Key](https://console.mistral.ai/)
- [Tavily API Key](https://tavily.com/)

### Installation

1. **Clone the repository** (if you haven't already):
   ```bash
   git clone https://github.com/yourusername/multi-agent-research-system.git
   cd multi-agent-research-system
   ```

2. **Create a virtual environment** (optional but recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Environment Variables:**
   Create a `.env` file in the root directory and add your API keys:
   ```env
   MISTRAL_API_KEY=your_mistral_api_key
   TAVILY_API_KEY=your_tavily_api_key
   ```

### Running the Application

To launch the web interface:
```bash
python -m streamlit run app.py
```
Open your browser and navigate to `http://localhost:8501`.

To run the pipeline in the terminal without UI:
```bash
python pipeline.py
```

## License
MIT License
