# 🎙️ Meeting Intelligence & RAG Assistant

An AI-powered meeting intelligence platform that transforms lengthy audio and video recordings into structured summaries, actionable insights, key decisions, and searchable knowledge through Retrieval-Augmented Generation (RAG).

The application supports English and Hinglish recordings, enabling users to interact with meeting content through natural language questions without manually reviewing entire recordings.

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [Proposed Solution](#-proposed-solution)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Technical Implementation](#-technical-implementation)
- [Technology Stack](#-technology-stack)
- [Project Structure](#-project-structure)
- [Installation and Setup](#-installation-and-setup)
- [How to Use](#-how-to-use)
- [Example Use Case](#-example-use-case)
- [Engineering Challenges](#-engineering-challenges)
- [Testing and Evaluation](#-testing-and-evaluation)
- [Limitations](#-limitations)
- [Future Enhancements](#-future-enhancements)
- [Author](#-author)

---

## 📌 Overview

Meetings generate valuable information, including important decisions, action items, responsibilities, deadlines, and unresolved questions.

However, extracting this information from long recordings is time-consuming and inefficient.

Meeting Intelligence & RAG Assistant addresses this challenge by combining speech recognition, natural language processing, large language models, vector embeddings, and semantic retrieval into a unified application.

The system processes recordings through a modular AI pipeline and provides an interactive interface for exploring meeting content.

---

## 🎯 Problem Statement

Traditional meeting documentation presents several challenges:

- Manually reviewing lengthy recordings consumes significant time.
- Important decisions and responsibilities can be overlooked.
- Searching unstructured audio and video content is difficult.
- Multilingual conversations create transcription challenges.
- Long transcripts can exceed language model context limits.
- General-purpose AI systems may generate information unsupported by the original conversation.

The objective of this project is to automate meeting analysis while keeping question-answering grounded in the original transcript.

---

## 💡 Proposed Solution

The application converts unstructured meeting recordings into structured, searchable information.

```mermaid
flowchart LR
    A["Audio / Video Recording"] --> B["Speech Recognition"]
    B --> C["Meeting Transcript"]
    C --> D["AI-Powered Analysis"]
    D --> E["Meeting Summary"]
    D --> F["Action Items"]
    D --> G["Key Decisions"]
    C --> H["Vector Database"]
    H --> I["Interactive Q&A"]
```

**Figure 1: High-level overview of the proposed solution.**

Instead of relying exclusively on generated summaries, users can also ask specific questions through a retrieval-based question-answering system.

---

## 🚀 Key Features

| Feature | Description |
|---|---|
| Audio and Video Processing | Processes YouTube URLs and accessible local media files |
| Automated Transcription | Converts spoken conversations into text |
| Multilingual Support | Supports English and Hinglish recordings |
| Translation | Converts supported Hinglish speech into English transcripts |
| Intelligent Summarization | Generates concise summaries from long transcripts |
| Meeting Title Generation | Automatically generates a relevant meeting title |
| Action Item Extraction | Identifies tasks, owners, and mentioned deadlines |
| Decision Extraction | Identifies important decisions from conversations |
| Open Question Extraction | Identifies unresolved topics requiring follow-up |
| Semantic Search | Retrieves relevant transcript segments |
| RAG-Based Q&A | Answers questions using retrieved transcript context |
| Interactive Dashboard | Displays meeting insights and conversational Q&A |
| Pipeline Status Tracking | Displays the progress of processing stages |
| Error Handling | Reports processing errors through the interface |

---

## 🏗️ System Architecture

The application follows a modular architecture separating audio processing, transcription, AI analysis, vector storage, retrieval, and presentation.

```mermaid
flowchart TD
    A["User Interface"] --> B["Input Processing"]

    B --> C{"Input Source"}

    C -->|YouTube URL| D["Audio Extraction"]
    C -->|Local Media File| E["Audio Conversion"]

    D --> F["Audio Chunking"]
    E --> F

    F --> G{"Selected Language"}

    G -->|English| H["Whisper Speech Recognition"]
    G -->|Hinglish| I["Sarvam Speech-to-Text Translation"]

    H --> J["Combined Transcript"]
    I --> J

    J --> K["Summarization Module"]
    J --> L["Information Extraction Module"]
    J --> M["Embedding Generation"]

    K --> N["Title and Summary"]
    L --> O["Actions, Decisions and Questions"]
    M --> P["Chroma Vector Database"]

    P --> Q["Semantic Retriever"]
    R["User Question"] --> Q
    Q --> S["LLM Response Generation"]

    N --> T["Interactive Dashboard"]
    O --> T
    S --> T
```

**Figure 2: Complete system architecture of the Meeting Intelligence & RAG Assistant.**

### Architectural Components

1. **Presentation Layer:** A Streamlit interface for input, analysis, and interactive Q&A.
2. **Audio Processing Layer:** Downloads, converts, and segments audio recordings.
3. **Transcription Layer:** Routes recordings to the appropriate speech-processing engine.
4. **Intelligence Layer:** Generates summaries and extracts actionable information.
5. **Storage Layer:** Stores transcript embeddings in Chroma.
6. **Retrieval Layer:** Retrieves semantically relevant transcript segments.
7. **Generation Layer:** Produces context-based answers using a language model.

---

## ⚙️ Technical Implementation

### 1. Audio Processing Pipeline

The audio processor accepts a YouTube URL or a local audio/video file path accessible to the application.

Responsibilities include:

- Downloading audio from online recordings.
- Converting local media files into WAV format.
- Converting local audio to mono with a 16 kHz sample rate.
- Splitting recordings into manageable 10-minute chunks.
- Passing audio segments to the transcription module.

**Implementation:** `utils/audio_processor.py`

```mermaid
flowchart LR
    A["Input Media"] --> B["Audio Extraction / Conversion"]
    B --> C["WAV Audio"]
    C --> D["10-Minute Segments"]
    D --> E["Transcription Engine"]
```

**Figure 3: Audio extraction and preprocessing pipeline.**

### 2. Multilingual Speech Recognition

The application uses different transcription engines depending on the selected language.

| Language | Processing Engine | Output |
|---|---|---|
| English | OpenAI Whisper | English transcript |
| Hinglish | Sarvam AI | English translated transcript |

The Whisper model is loaded lazily and reused during transcription.

For Hinglish recordings, the Sarvam synchronous speech-processing integration uses smaller audio segments to accommodate its configured input-duration constraint.

The audio is divided into 25-second pieces, leaving a safety margin below the 30-second limit noted in the implementation.

```mermaid
flowchart TD
    A["Audio Chunk"] --> B{"Language Selection"}

    B -->|English| C["Whisper Model"]
    B -->|Hinglish| D["Split into 25-Second Pieces"]

    D --> E["Sarvam Translation API"]
    E --> F["Combine Translated Pieces"]
    C --> G["Final Transcript"]
    F --> G
```

**Figure 4: Language-aware transcription workflow.**

Additional implementation details:

- Environment-configurable transcription models.
- HTTP request timeout for external transcription requests.
- API response error handling.
- Cleanup of temporary Sarvam audio pieces.

**Implementation:** `core/transcriber.py`

---

### 3. Intelligent Transcript Summarization

Long transcripts cannot always be efficiently processed in a single language model request.

The application uses a map-reduce-inspired summarization strategy.

| Parameter | Configuration |
|---|---|
| Transcript chunk size | 3,000 characters |
| Chunk overlap | 200 characters |
| Language model | Mistral Small |
| Temperature | 0.3 |

Each transcript segment is summarized independently. The resulting partial summaries are combined and processed again to produce a unified meeting summary.

```mermaid
flowchart TD
    A["Complete Transcript"] --> B["Text Splitting"]

    B --> C["Chunk 1"]
    B --> D["Chunk 2"]
    B --> E["Chunk N"]

    C --> F["Partial Summary 1"]
    D --> G["Partial Summary 2"]
    E --> H["Partial Summary N"]

    F --> I["Combine Partial Summaries"]
    G --> I
    H --> I

    I --> J["Final Summary Generation"]
    J --> K["Structured Meeting Summary"]
```

**Figure 5: Map-reduce-inspired summarization architecture.**

This approach reduces the amount of text processed in individual summarization requests and preserves context through overlapping chunks.

The title-generation module also produces a short meeting title using the initial portion of the transcript.

**Implementation:** `core/summarizer.py`

---

### 4. Structured Information Extraction

The information extraction module uses specialized prompts to identify three categories of meeting intelligence.

#### Action Items

- Task description
- Responsible person
- Deadline, when mentioned

#### Key Decisions

- Important decisions made during the meeting.
- Relevant agreements and conclusions.

#### Open Questions

- Unresolved questions.
- Topics requiring further discussion.
- Pending follow-up activities.

```mermaid
flowchart TD
    A["Meeting Transcript"] --> B["Information Extraction"]

    B --> C["Action Item Prompt"]
    B --> D["Decision Extraction Prompt"]
    B --> E["Open Question Prompt"]

    C --> F["Tasks and Responsibilities"]
    D --> G["Key Decisions"]
    E --> H["Unresolved Questions"]
```

**Figure 6: Prompt-based information extraction workflow.**

**Implementation:** `core/extractor.py`

---

### 5. Vector Embedding and Storage

To enable semantic search, the transcript is divided into smaller text segments.

Each segment is converted into a numerical vector representation using a sentence embedding model.

| Parameter | Value |
|---|---|
| Embedding model | all-MiniLM-L6-v2 |
| Chunk size | 500 characters |
| Chunk overlap | 50 characters |
| Vector database | Chroma |
| Retrieval strategy | Similarity search |
| Top-K retrieval | 4 documents |
| Persistence directory | vector_db |

Each document contains its text and chunk-index metadata.

```mermaid
flowchart LR
    A["Meeting Transcript"] --> B["Text Chunks"]
    B --> C["Embedding Model"]
    C --> D["Vector Embeddings"]
    D --> E["Chroma Vector Database"]
```

**Figure 7: Transcript embedding and vector storage pipeline.**

**Implementation:** `core/vector_store.py`

---

### 6. Retrieval-Augmented Generation (RAG)

Retrieval-Augmented Generation combines semantic search with language model generation.

Rather than providing the entire meeting transcript for every question, the retriever selects the four most relevant transcript segments.

The retrieved context is passed to the language model alongside the user's question.

```mermaid
flowchart TD
    A["User Question"] --> B["Semantic Search"]

    C["Chroma Vector Database"] --> B

    B --> D["Top 4 Relevant Transcript Chunks"]

    D --> E["Context Construction"]
    A --> E

    E --> F["Context-Aware Prompt"]
    F --> G["Language Model"]
    G --> H["Generated Answer"]
```

**Figure 8: Retrieval-Augmented Generation question-answering architecture.**

The question-answering prompt instructs the language model to:

- Answer using only the provided meeting context.
- Remain concise and precise.
- Indicate when requested information is unavailable.

When the answer is not supported by the retrieved content, the model is instructed to respond:

> I could not find this information in the meeting transcript.

This prompt-based grounding is designed to reduce unsupported responses, although it does not guarantee factual correctness.

**Implementation:** `core/rag_engine.py`

---

### 7. Interactive User Interface

The application provides a dashboard with the following sections:

- Recording source input.
- Language selection.
- Processing status.
- Generated meeting title.
- Meeting summary.
- Transcript display.
- Action items.
- Key decisions.
- Open questions.
- Interactive meeting Q&A.

The interface uses session state to retain analysis results and conversational history during a user session.

**Implementation:** `app.py`

```mermaid
flowchart TD
    A["Enter Recording Source"] --> B["Select Language"]
    B --> C["Run Analysis"]
    C --> D["View Meeting Insights"]
    D --> E["Ask a Question"]
    E --> F["Retrieve Relevant Context"]
    F --> G["Display Answer"]
    G --> E
```

**Figure 9: End-user application workflow.**

---

## 🛠️ Technology Stack

| Category | Technology |
|---|---|
| Programming Language | Python |
| User Interface | Streamlit |
| Audio Extraction | yt-dlp |
| Audio Processing | FFmpeg, Pydub |
| English Transcription | OpenAI Whisper |
| Hinglish Transcription | Sarvam AI |
| Language Model | Mistral AI |
| LLM Orchestration | LangChain |
| Pipeline Composition | LangChain Expression Language (LCEL) |
| Embeddings | Hugging Face Sentence Transformers |
| Vector Database | ChromaDB |
| Configuration | Python-dotenv |
| Version Control | Git, GitHub |

---

## 📂 Project Structure

```text
Meeting-Intelligence-RAG-Assistant/
│
├── app.py
├── main.py
├── test.py
├── Requirements.txt
├── .gitignore
│
├── core/
│   ├── extractor.py
│   ├── rag_engine.py
│   ├── summarizer.py
│   ├── transcriber.py
│   └── vector_store.py
│
└── utils/
    └── audio_processor.py
```

### Module Responsibilities

| File | Responsibility |
|---|---|
| app.py | Interactive application and processing orchestration |
| main.py | Standalone entry point |
| test.py | Manual pipeline smoke-test script |
| audio_processor.py | Audio extraction, conversion and chunking |
| transcriber.py | Language-aware speech recognition |
| summarizer.py | Meeting title and summary generation |
| extractor.py | Action, decision and question extraction |
| vector_store.py | Embedding generation and semantic retrieval |
| rag_engine.py | Context-based question answering |

---

## ⚡ Installation and Setup

### Prerequisites

- Python
- Git
- FFmpeg installed and available in the system PATH
- Mistral AI API key
- Sarvam AI API key for Hinglish processing
- Internet connectivity for external AI services

### Step 1: Clone the Repository

```bash
git clone https://github.com/GauravS28/Meeting-Intelligence-RAG-Assistant.git

cd Meeting-Intelligence-RAG-Assistant
```

### Step 2: Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

On Linux or macOS:

```bash
source .venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install -r Requirements.txt
```

If python-dotenv is missing from the installed dependencies:

```bash
pip install python-dotenv
```

### Step 4: Configure Environment Variables

Create a `.env` file in the project root.

```env
MISTRAL_API_KEY=your_mistral_api_key

SARVAM_API_KEY=your_sarvam_api_key

WHISPER_MODEL=small

SARVAM_STT_MODEL=saaras:v2.5
```

The Sarvam API key is required when using the Hinglish transcription option.

Never commit API credentials or `.env` files to a public repository.

### Step 5: Verify FFmpeg Installation

```bash
ffmpeg -version
```

### Step 6: Launch the Application

```bash
streamlit run app.py
```

Open the local application in your browser:

```text
http://localhost:8501
```

The first run may take additional time because transcription and embedding models may need to be downloaded.

---

## 📖 How to Use

1. Launch the Streamlit application.
2. Enter a supported YouTube URL or an accessible local media file path.
3. Select English or Hinglish.
4. Click the Analyse button.
5. Wait for the audio-processing and AI-analysis pipeline to complete.
6. Review the generated transcript and meeting insights.
7. Ask natural language questions about the recording.

For local files, the specified path must be accessible to the machine running the application.

---

## 💬 Example Use Case

Consider a software development team conducting a project planning meeting.

An illustrative transcript might contain:

> We agreed to complete the authentication module by Friday.
> Rahul will implement the login workflow, while Priya will
> prepare the test cases. The deployment date has not yet
> been finalized.

The application is designed to produce outputs similar to the following.

### Generated Title

Software Development Sprint Planning

### Meeting Summary

- Authentication module is the current priority.
- Login workflow and testing responsibilities have been assigned.
- Deployment scheduling remains unresolved.

### Action Items

| Task | Owner | Deadline |
|---|---|---|
| Implement login workflow | Rahul | Friday, as stated for the authentication module |
| Prepare test cases | Priya | Not specified |

### Key Decisions

- Prioritize completion of the authentication module.

### Open Questions

- What is the final deployment date?

### Interactive Question Answering

**Question:** Who is responsible for implementing the login workflow?

**Example Answer:** Rahul is responsible for implementing the login workflow.

**Question:** What is the confirmed deployment date?

**Example Answer:** I could not find this information in the meeting transcript.

These examples are illustrative and are not measured evaluation results.

---

## 🧠 Engineering Challenges

### Challenge 1: Handling Long Audio Recordings

Processing long recordings as a single audio file can create memory and processing challenges.

**Approach:** Split audio into smaller segments and combine the resulting transcripts.

### Challenge 2: External API Duration Constraints

The Hinglish transcription integration must account for the synchronous transcription service's audio-duration constraint.

**Approach:** Process audio in 25-second pieces with a safety margin and clean up temporary files after processing.

### Challenge 3: Long Language Model Context

Lengthy transcripts can make single-request summarization inefficient.

**Approach:** Generate summaries independently for overlapping transcript chunks and combine them into a final summary.

### Challenge 4: Unsupported AI Responses

Language models can generate answers that are not present in the original recording.

**Approach:** Use semantic retrieval to ground responses in relevant transcript segments and instruct the model to return an explicit fallback when information is unavailable.

### Challenge 5: Multilingual Conversations

English and Hinglish recordings require different speech-processing approaches.

**Approach:** Implement language-based routing between local English transcription and external speech-to-English translation.

### Challenge 6: Separation of Responsibilities

Combining audio processing, transcription, summarization, and retrieval into a single module makes maintenance difficult.

**Approach:** Organize functionality into dedicated modules with clearly defined responsibilities.

---

## 🧪 Testing and Evaluation

The repository includes a manual smoke-test script for inspecting the audio-processing, transcription, summarization, and information-extraction pipeline.

```bash
python test.py
```

The script uses a configured example video source and prints generated outputs for manual inspection.

### Recommended Evaluation Framework

| Component | Evaluation Criteria |
|---|---|
| Transcription | Word error rate and language coverage |
| Summarization | Factual consistency and key-point coverage |
| Action Items | Task, owner and deadline extraction accuracy |
| Retrieval | Recall@K and relevance of retrieved chunks |
| Question Answering | Groundedness and answer correctness |
| Unsupported Questions | Correct abstention behaviour |
| Performance | End-to-end processing latency |

Automated evaluation datasets, regression tests, and quantitative benchmarks are planned improvements rather than completed features.

---

## ⚠️ Limitations

- Transcription quality depends on recording clarity, background noise, and accents.
- Processing time increases with recording duration.
- External AI services require valid API credentials and network access.
- Prompt-based grounding does not eliminate hallucinations completely.
- Speaker diarization and timestamp-level answer citations are not implemented.
- Persistent vector storage requires improved per-meeting and per-user isolation.
- The application does not currently implement production-grade authentication or access control.
- The existing smoke test does not provide automated accuracy measurements.

The application is a functional engineering prototype and should not be used to process sensitive recordings without appropriate privacy protections and authorization.

---

## 🔮 Future Enhancements

- [ ] Speaker identification and diarization
- [ ] Timestamp-based transcript navigation
- [ ] Source citations for generated answers
- [ ] Per-meeting vector collection isolation
- [ ] Multi-meeting knowledge search
- [ ] User authentication and authorization
- [ ] Structured JSON output validation
- [ ] Automated RAG evaluation framework
- [ ] Background processing and task queues
- [ ] Transcription caching
- [ ] Docker-based deployment
- [ ] REST API integration
- [ ] Production monitoring and observability
- [ ] Privacy-focused data retention policies
- [ ] Integration with meeting platforms

---

## 🎓 Key Learning Outcomes

This project demonstrates practical experience in:

- End-to-end AI application development.
- Multilingual speech-processing pipelines.
- Large language model integration.
- Prompt engineering.
- Map-reduce-inspired text summarization.
- Semantic search and vector representations.
- Retrieval-Augmented Generation.
- External API integration.
- Modular software architecture.
- AI reliability and grounding considerations.

---

## 👨‍💻 Author

**Gaurav Singh**

Software Engineer | Full-Stack Development | Generative AI

- GitHub: [GauravS28](https://github.com/GauravS28)
- LinkedIn: [Gaurav Singh](https://www.linkedin.com/in/gaurav-singh-2a417228)

---

⭐ If you find this project useful, consider giving the repository a star.
