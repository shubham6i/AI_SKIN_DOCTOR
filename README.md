# Voice of Patient 🎙️

## About
Voice of Patient is a Python-based project that records patient audio through a microphone and converts speech into text using Groq Whisper API.

## Technologies Used
- Python
- SpeechRecognition
- PyAudio
- Pydub
- FFmpeg
- Groq API
- Whisper Large V3

## Features
- Records audio using a microphone.
- Converts audio into MP3 format.
- Transcribes patient speech into text.
- Displays the transcribed text.

## Installation

```bash
pip install SpeechRecognition pydub pyaudio groq python-dotenv
```

Install FFmpeg separately.

## Environment Setup

Create a `.env` file:

```env
GROQ_API_KEY=your_api_key
WHISPER_MODEL=whisper-large-v3
```

## Run the Project

```bash
python voice_of_patient.py
```

## Workflow

Microphone → Audio Recording → MP3 Conversion → Groq Whisper API → Text Transcription

## Author
Shubham
