# Rehbar
## Project Overview
**Rehbar** is a Retrieval-Augmented Generation (RAG) application. It allows users to upload PDFs and Word documents, ask questions via voice, and receive accurate, AI-generated text and spoken answers grounded strictly in the uploaded documents.

**Key Features:**
- Multi-document parsing and text chunking.
- High-speed voice input processing (Speech-to-Text).
- Semantic search via Vector Database.
- Conversational AI output (LLM).
- Voice output (Text-to-Speech).

## System Architecture & Flow
The Pipeline consists of 5 Phases:
1. **Ingestion**: Document upload -> Text extraction -> 500-character chunking -> Embedding generation -> Vector DB storage.
2. **Input**: Capture user audio -> Stream to backend.
3. **Transcription**: Speech-to-Text (STT) conversion.
4. **Retrieval & Generation (RAG)**: Embed query -> Vector Search -> Prompt construction -> LLM generation.
5. **Output**: Return JSON text -> Text-to-Speech (TTS) conversion -> Stream audio back to UI.

## Tech Stack
- **Frontend**: Flutter (Dart)
- **Backend**: Python, FastAPI
- **AI & Orchestration**: LangChain / LlamaIndex
- **Vector Database**: Pinecone / ChromaDB *(Specify your choice)*
- **Speech Services**: Whisper / Deepgram / ElevenLabs *(Specify your choices)*
- **LLM**: OpenAI / Gemini *(Specify your choice)*

## Repository Structure
```text
rehbar/
├── frontend/     # Contains all Flutter UI code, state management, and API connection logic
├── backend/      # Contains the FastAPI server, routing, and core logic
├── ai_pipeline/  # Scripts for text extraction, chunking, embeddings, and LLM prompting
└── database/     # Vector DB connection scripts and storage logic
```
## Prerequisites
Ensure you have the following installed to run the project locally:
- Python 3.9+
- Flutter SDK & Dart
- Android Studio / Xcode (for emulators)
- Git

## API Documentation
### POST `/upload`
- **Expected Payload:** Form-data containing the `file` (PDF/Word).
- **Description:** Handles document text extraction, chunking (500 characters), embedding generation, and vector DB storage.
- **Response:** JSON indicating success or failure of the ingestion process.

### POST `/ask`
- **Expected Payload:** Audio file or stream.
- **Description:** Handles STT transcription of the audio, performs vector search (RAG) to build the prompt, queries the LLM, and converts the text answer to speech (TTS).
- **Response:** JSON response format containing the text answer and audio URL/stream.

## Deployment
*(To be filled later)*
- Instructions on how the backend is hosted (e.g., Dockerized and deployed to AWS, Render, or DigitalOcean).
- Instructions on building the Flutter app for production (APK for Android, IPA for iOS).

## Future Roadmap
Features planned for after the MVP phase:
- User authentication and account creation.
- Persistent chat history.
- Support for additional file types (CSV, Excel, plain text).
- Multi-language support.
