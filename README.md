# 🎬 AI Video Assistant

> Transform YouTube videos and local audio/video files into structured knowledge using Speech Recognition, Generative AI, and Retrieval-Augmented Generation (RAG).

**AI Video Assistant** is an AI-powered application that automatically transcribes video content, generates intelligent summaries, extracts important meeting insights, and allows users to interact with video content through a conversational AI interface.

Instead of watching an entire video again, users can simply ask questions and receive context-aware answers based on its transcript.

## ✨ Key Features

- **Video & Audio Processing:** Accepts YouTube URLs and local audio/video files.
- **Automatic Transcription:** Converts speech into text using OpenAI Whisper.
- **Multilingual Transcription:** Supports English transcription through Whisper and Hinglish input through Sarvam AI's speech-to-text translation API.
- **AI-Powered Summarization:** Generates concise, structured summaries using Mistral AI.
- **Automatic Title Generation:** Creates meaningful titles from video transcripts.
- **Action Item Extraction:** Identifies tasks, responsible persons, and deadlines when mentioned.
- **Key Decision Extraction:** Identifies important decisions discussed in the video.
- **Open Question Extraction:** Extracts unresolved questions and follow-up topics.
- **RAG-Based Question Answering:** Enables users to ask questions and receive answers grounded in the video transcript.
- **Interactive Web Interface:** Provides a Streamlit-based interface with processing status, results, and conversational chat.

## 🏗️ System Architecture

The application follows a modular architecture that separates media processing, transcription, AI analysis, vector storage, and question answering.

### Processing Pipeline

```text
       YouTube URL / Local Audio-Video
                    |
                    ▼
          Audio Processing Module
             (yt-dlp / pydub)
                    |
                    ▼
             Audio Conversion
                (WAV Format)
                    |
                    ▼
              Audio Chunking
                    |
                    ▼
            Speech Transcription
             (Whisper / Sarvam)
                    |
                    ▼
              Full Transcript
                    |
          ┌─────────┼──────────┐
          ▼         ▼          ▼
       Title     Summary    Information
     Generation Generation  Extraction
                              |
                    ┌─────────┼──────────┐
                    ▼         ▼          ▼
                Action     Key        Open
                 Items   Decisions   Questions
                    |
                    ▼
             Transcript Chunking
                    |
                    ▼
             Text Embeddings
           (Hugging Face Model)
                    |
                    ▼
             ChromaDB Vector Store
                    |
                    ▼
             Semantic Retrieval
                    |
                    ▼
              RAG Pipeline
             (LangChain LCEL)
                    |
                    ▼
                Mistral AI
                    |
                    ▼
             Context-Aware Answers
                    |
                    ▼
             Interactive Chat
```

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Frontend | Streamlit |
| Speech Recognition | OpenAI Whisper |
| Multilingual Transcription | Sarvam AI |
| Large Language Model | Mistral AI |
| LLM Orchestration | LangChain, LCEL |
| Embeddings | Hugging Face Sentence Transformers |
| Vector Database | ChromaDB |
| Text Processing | Recursive Character Text Splitter |
| Video Downloading | yt-dlp |
| Audio Processing | Pydub, FFmpeg |
| Environment Management | Python-dotenv |

## 📂 Project Structure

```text
AI-Video-Assistant/
│
├── core/
│   ├── extractor.py
│   ├── rag_engine.py
│   ├── summarizer.py
│   ├── transcriber.py
│   └── vector_store.py
│
├── utils/
│   └── audio_processor.py
│
├── .gitignore
├── README.md
├── Requirements.txt
├── app.py
├── main.py
└── test.py
```

### Module Description

**1. `utils/audio_processor.py`**
- Downloads audio from YouTube using yt-dlp.
- Converts local audio/video files into WAV format.
- Processes audio into manageable chunks.
- Prepares audio files for transcription.

**2. `core/transcriber.py`**
- Loads the Whisper speech recognition model.
- Transcribes audio chunks into text.
- Supports Sarvam AI for Hinglish transcription and English translation.
- Combines individual transcripts into a complete transcript.

**3. `core/summarizer.py`**
- Uses Mistral AI through LangChain.
- Splits long transcripts into smaller text chunks.
- Implements a map-reduce summarization approach.
- Generates a concise final summary.
- Generates a meaningful title for the video or meeting.

**4. `core/extractor.py`**
- Extracts actionable tasks from transcripts.
- Identifies key decisions.
- Identifies unresolved questions and follow-up topics.
- Uses LLM-powered prompt chains for structured extraction.

**5. `core/vector_store.py`**
- Splits transcripts into smaller text chunks.
- Generates embeddings using Hugging Face Sentence Transformers.
- Stores embeddings in ChromaDB.
- Creates a similarity-based retriever for relevant information retrieval.

**6. `core/rag_engine.py`**
- Builds the Retrieval-Augmented Generation pipeline.
- Retrieves relevant transcript chunks using semantic similarity.
- Combines retrieved context with user questions.
- Generates context-aware answers using Mistral AI.
- Uses LangChain Expression Language (LCEL) to orchestrate the pipeline.

**7. `app.py`**
- Provides the interactive Streamlit interface.
- Accepts YouTube URLs and local file paths.
- Displays processing status and generated results.
- Provides an interactive chat interface for asking questions about the processed content.

**8. `main.py`**
- Provides a command-line interface.
- Executes the complete processing pipeline.
- Displays summaries and extracted insights.
- Supports interactive RAG-based question answering through the terminal.

## ⚙️ Installation & Setup

### Prerequisites

Make sure you have installed:

- Python 3.10 or above
- FFmpeg
- Git
- Mistral AI API key
- Sarvam AI API key (required for Hinglish transcription)

### 1. Clone the Repository

```bash
git clone https://github.com/pratapsinghtushar870/AI-Video-Assistant.git

cd AI-Video-Assistant
```

### 2. Create a Virtual Environment

**Windows:**

```bash
python -m venv .venv

.venv\Scripts\activate
```

**Linux / macOS:**

```bash
python -m venv .venv

source .venv/bin/activate
```

### 3. Install Dependencies

```bash
python -m pip install --upgrade pip

pip install -r Requirements.txt
```

### 4. Install FFmpeg

FFmpeg is required for audio extraction and conversion.

**Windows:**

Install FFmpeg and ensure its `bin` directory is added to the system PATH.

Verify installation:

```bash
ffmpeg -version
```

### 5. Configure Environment Variables

Create a `.env` file in the project root directory.

Add the following credentials:

```env
MISTRAL_API_KEY=your_mistral_api_key

SARVAM_API_KEY=your_sarvam_api_key

WHISPER_MODEL=small
```

**Note:**
- `MISTRAL_API_KEY` is required for summarization, title generation, information extraction, and RAG-based question answering.
- `SARVAM_API_KEY` is required when selecting Hinglish transcription.
- `WHISPER_MODEL` controls the local Whisper model. The default is `small`.

Never upload your `.env` file or expose API credentials publicly.

## 🚀 Running the Application

### Option 1: Streamlit Web Application

Run the following command:

```bash
streamlit run app.py
```

Open the local URL displayed in your terminal, usually:

```text
http://localhost:8501
```

### Option 2: Command-Line Interface

Run:

```bash
python main.py
```

Enter a YouTube URL or local media file path when prompted.

Select the transcription language:

```text
english / hinglish
```

After processing, the application displays the generated summary, action items, key decisions, and open questions.

You can then interact with the video through the terminal-based RAG chatbot.

## 🧠 How RAG Works in This Project

The application uses Retrieval-Augmented Generation to provide answers based on the actual content of a processed video.

The RAG workflow consists of the following stages:

**1. Document Chunking**

The complete transcript is divided into smaller chunks using Recursive Character Text Splitter.

- Chunk size: 500 characters
- Chunk overlap: 50 characters

**2. Embedding Generation**

Each chunk is converted into a numerical vector using the Hugging Face embedding model:

`all-MiniLM-L6-v2`

**3. Vector Storage**

The generated embeddings are stored in ChromaDB using a persistent local directory.

**4. Semantic Retrieval**

When a user asks a question, the retriever searches for the four most relevant transcript chunks using similarity-based search.

**5. Context Augmentation**

The retrieved chunks are passed as context alongside the user's question.

**6. Answer Generation**

Mistral AI generates a response based on the retrieved transcript context.

The system is instructed to avoid making unsupported claims when the requested information is not available in the transcript.

## 📌 Example Use Cases

- Summarizing long educational YouTube videos.
- Extracting important points from online lectures.
- Analyzing recorded meetings.
- Identifying action items and decisions from discussions.
- Asking specific questions about long video recordings.
- Converting video content into searchable knowledge.

## 🔮 Future Improvements

- Support for additional languages and transcription providers.
- Timestamp-based transcript navigation.
- Source references for retrieved answers.
- Persistent chat history across application sessions.
- Cloud-based vector database integration.
- Video chapter and topic detection.
- Deployment with Docker and cloud hosting.

## 🔒 Security

- Store API credentials in environment variables.
- Keep `.env` excluded from version control.
- Do not commit private credentials, downloaded media, or unnecessary generated files.
- Respect the copyright and usage policies of media sources.

## 👨‍💻 Author

**Tushar Pratap Singh**

B.Tech – Electronics and Communication Engineering

GitHub: [@pratapsinghtushar870](https://github.com/pratapsinghtushar870)

Project Repository: [AI-Video-Assistant](https://github.com/pratapsinghtushar870/AI-Video-Assistant)

---

⭐ If you find this project interesting, consider giving the repository a star!
