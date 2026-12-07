# 🤖 AI News Aggregator

An intelligent, automated news aggregation platform that collects, processes, summarizes, ranks, and delivers the most relevant AI and technology news from multiple sources using Large Language Models (LLMs).

The system integrates **OpenAI, Anthropic, and YouTube** to extract the latest updates and uses a multi-agent AI architecture to generate structured summaries, evaluate relevance, and rank articles. The top 10 most relevant articles are delivered through personalized HTML email digests.

---

## 🚀 Key Features

- **Multi-Source Data Ingestion:** Automatically collects content from OpenAI, Anthropic, and YouTube.
- **YouTube Transcript Extraction:** Extracts video transcripts using the YouTube Transcript API.
- **Multi-Agent AI Architecture:** Uses specialized AI agents for content summarization, relevance evaluation, and ranking.
- **LLM-Powered Summarization:** Generates concise and structured summaries using GPT-4.1 and GPT-4o-mini.
- **Personalized Relevance Scoring:** Evaluates articles on a scale of 0–10 based on their relevance to the user's interests.
- **Intelligent Article Ranking:** Ranks collected articles according to their relevance scores.
- **Duplicate Detection:** Prevents duplicate content from being stored and processed repeatedly.
- **Automated Email Delivery:** Generates personalized HTML email digests containing the top 10 ranked articles.
- **Persistent Storage:** Uses PostgreSQL and SQLAlchemy for reliable data management.
- **Docker Integration:** Uses Docker to simplify local PostgreSQL database setup.

---

## 🏗️ System Architecture

The application follows a modular, multi-stage architecture where raw content is transformed into personalized news digests.

### High-Level Workflow

```text
       ┌──────────────────────────────┐
       │       NEWS SOURCES           │
       └──────────────────────────────┘
                    │
          ┌─────────┼──────────┐
          │         │          │
          ▼         ▼          ▼
       OpenAI   Anthropic   YouTube
          │         │          │
          │         │    Transcript API
          │         │          │
          └─────────┼──────────┘
                    │
                    ▼
       ┌──────────────────────────────┐
       │     1. DATA INGESTION        │
       │  Collect and extract content │
       └──────────────────────────────┘
                    │
                    ▼
       ┌──────────────────────────────┐
       │     2. DATA PROCESSING       │
       │  Clean and normalize content │
       └──────────────────────────────┘
                    │
                    ▼
       ┌──────────────────────────────┐
       │     3. DUPLICATE DETECTION   │
       │  Check existing database    │
       └──────────────────────────────┘
                    │
                    ▼
       ┌──────────────────────────────┐
       │     4. AI PROCESSING         │
       │                              │
       │  Agent 1: Summarization      │
       │  Agent 2: Relevance Scoring  │
       │  Agent 3: Ranking            │
       └──────────────────────────────┘
                    │
                    ▼
       ┌──────────────────────────────┐
       │       PostgreSQL             │
       │  Store processed articles   │
       └──────────────────────────────┘
                    │
                    ▼
       ┌──────────────────────────────┐
       │     5. EMAIL GENERATION      │
       │  Generate HTML News Digest  │
       └──────────────────────────────┘
                    │
                    ▼
       ┌──────────────────────────────┐
       │      EMAIL DELIVERY          │
       │  Top 10 Relevant Articles   │
       └──────────────────────────────┘
```

---

## 🧠 Multi-Agent AI Architecture

The project uses a three-agent architecture to process collected content and transform it into meaningful, personalized news.

Each agent is responsible for a specific task.

### Agent 1: Content Summarization Agent

**Model:** GPT-4.1

Responsibilities:
- Processes the extracted content from different sources.
- Generates concise and meaningful summaries.
- Converts unstructured content into structured information.
- Extracts important information and key takeaways.
- Maintains consistency across summaries from different platforms.

### Agent 2: Relevance Evaluation Agent

**Model:** GPT-4o-mini

Responsibilities:
- Evaluates articles based on their relevance to the user's interests.
- Assigns a relevance score between 0 and 10.
- Identifies articles that provide meaningful technical or industry updates.
- Helps filter out less relevant information.

### Agent 3: Ranking and Email Generation Agent

**Model:** GPT-4o-mini

Responsibilities:
- Processes relevance scores and ranks the collected articles.
- Selects the top 10 most relevant articles.
- Generates structured email content.
- Creates personalized HTML email introductions and article descriptions.
- Prepares the final news digest for delivery.

---

## ⚙️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application development |
| OpenAI API | LLM-powered summarization and AI agents |
| GPT-4.1 | Content processing and summarization |
| GPT-4o-mini | Relevance evaluation and digest generation |
| PostgreSQL | Persistent relational database |
| SQLAlchemy | Database ORM and query management |
| Docker | Local database containerization |
| YouTube Transcript API | YouTube transcript extraction |
| Pydantic | Structured AI response validation |
| Python-dotenv | Environment variable management |
| uv | Python dependency and environment management |

---

## 🔄 Application Pipeline

The application executes an automated five-stage pipeline.

### Stage 1: Content Collection

The ingestion layer collects content from three different platforms:

- **OpenAI:** Extracts updates, announcements, and technical articles.
- **Anthropic:** Collects AI-related news and research updates.
- **YouTube:** Retrieves video information and extracts transcripts using the YouTube Transcript API.

All collected information is passed to the processing layer.

### Stage 2: Data Processing and Normalization

The collected data is processed into a consistent structure.

This stage involves:
- Cleaning extracted content.
- Normalizing metadata.
- Extracting article titles, descriptions, URLs, and publication details.
- Preparing content for AI-based processing.

### Stage 3: Duplicate Detection and Database Storage

Before processing an article, the system checks whether it already exists in the PostgreSQL database.

SQLAlchemy handles database interactions.

This ensures:
- Duplicate articles are not unnecessarily processed.
- Previously collected content remains accessible.
- Processed articles can be retrieved for ranking and email generation.

### Stage 4: AI-Powered Content Processing

The collected articles are passed through the multi-agent architecture.

The agents:
1. Generate structured article summaries.
2. Evaluate article relevance using a 0–10 scoring system.
3. Rank articles based on their relevance.

The processed results are stored in PostgreSQL.

### Stage 5: Personalized Email Generation

The final stage generates a personalized HTML email digest.

The system:
- Selects the top 10 ranked articles.
- Generates an AI-powered email introduction.
- Includes article titles, summaries, relevance information, and source links.
- Formats everything into an HTML email.
- Delivers the final digest to the configured recipient.

---

## 🗄️ Database Architecture

The application uses PostgreSQL as its primary database and SQLAlchemy for database operations.

The database maintains information about collected content and its AI-generated results.

The data management layer supports:

- Article metadata storage.
- Source identification.
- Processed summaries.
- Relevance scores.
- Article ranking.
- Duplicate detection.
- Retrieval of articles for email generation.

Docker is used to run PostgreSQL locally without requiring a manual database installation.

---

## 📁 Project Structure

The project is organized into separate modules to maintain separation of concerns and simplify future development.

```text
AI-News-Aggregator/
│
├── agents/
│   ├── curator.py
│   ├── digest.py
│   └── email_agent.py
│
├── database/
│   ├── models.py
│   ├── connection.py
│   └── operations.py
│
├── scrapers/
│   ├── openai_scraper.py
│   ├── anthropic_scraper.py
│   └── youtube_scraper.py
│
├── utils/
│   └── ...
│
├── main.py
├── pyproject.toml
├── uv.lock
├── .env.example
├── .gitignore
└── README.md
```

*Note: This is a representative organizational structure. Adjust the directory and file names to match your actual repository.*

---

## 🛠️ Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/AI-News-Aggregator.git

cd AI-News-Aggregator
```

### 2. Install uv

The project uses `uv` for Python dependency management.

```bash
pip install uv
```

### 3. Create a Virtual Environment

```bash
uv venv
```

Activate the environment.

**macOS / Linux:**

```bash
source .venv/bin/activate
```

**Windows:**

```bash
.venv\Scripts\activate
```

### 4. Install Dependencies

```bash
uv sync
```

### 5. Configure Environment Variables

Create a `.env` file in the root directory.

```env
# OpenAI Configuration
OPENAI_API_KEY=your_openai_api_key

# Database Configuration
DATABASE_URL=postgresql://postgres:password@localhost:5432/mydatabase

# Email Configuration
EMAIL_HOST=your_smtp_host
EMAIL_PORT=your_smtp_port
EMAIL_ADDRESS=your_email
EMAIL_PASSWORD=your_email_password
RECIPIENT_EMAIL=recipient_email
```

Configure the variables according to the application's actual configuration.

**Important:** Never commit your `.env` file or expose API keys and email credentials in your repository.

### 6. Start PostgreSQL Using Docker

Make sure Docker Desktop is running.

Start a PostgreSQL container:

```bash
docker run --name ai-news-postgres \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=password \
  -e POSTGRES_DB=mydatabase \
  -p 5432:5432 \
  -d postgres:latest
```

Verify that the container is running:

```bash
docker ps
```

### 7. Run the Application

Once the environment and database are configured, execute:

```bash
python main.py
```

The application will execute the automated news aggregation pipeline.

---

## 📧 Output

After successful execution, the system generates an HTML email containing the top 10 ranked AI and technology articles.

Each article includes:

- Article title.
- AI-generated summary.
- Source information.
- Original article or video link.
- Relevance-based ranking.

The generated digest helps users stay updated with important developments without manually visiting multiple platforms.

---

## 🔮 Future Improvements

Potential improvements to extend the system:

- **More Data Sources:** Integrate additional news platforms, RSS feeds, blogs, and research repositories.
- **Advanced Personalization:** Allow users to configure topics, keywords, and preferred sources.
- **Scheduled Execution:** Implement automated daily execution using cron jobs or a task scheduler.
- **Web Dashboard:** Build a dashboard to browse articles, summaries, and relevance scores.
- **Vector Search:** Introduce embeddings and vector databases for semantic duplicate detection.
- **Feedback Mechanism:** Use user feedback to improve personalized article ranking.
- **Real-Time Notifications:** Add instant notifications for important AI announcements.
- **Improved Agent Orchestration:** Introduce more sophisticated agent coordination and evaluation mechanisms.

---

## 👨‍💻 Author

**Soumik Ghatak**

Final-Year B.Tech Information Technology Student

Jalpaiguri Government Engineering College

- GitHub: [@soumik7063](https://github.com/soumik7063)

---

## 📄 License

This project is developed for educational and personal learning purposes.

Add an appropriate open-source license before distributing or reusing the project.