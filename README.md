# AI Storytelling Pipeline

An end-to-end Generative AI application that transforms
user-provided topics into engaging educational stories
and converts them into audio narratives.

## Project Overview

This project integrates Large Language Models (LLMs)
with Text-to-Speech (TTS) technology to create an
automated storytelling pipeline.

## Pipeline Architecture

![Pipeline Architecture](.media/TTS Project Pipeline.png)

## Features

- Dynamic topic-based story generation
- LLM inference through IBM watsonx.ai
- Prompt engineering for educational content
- Automated text-to-speech conversion
- Interactive audio playback
- MP3 audio generation
- Secure credential management

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Application development |
| IBM watsonx.ai | Foundation model inference |
| Mistral Small 3.1 | Story generation |
| gTTS | Text-to-speech conversion |
| Jupyter Notebook | Development and demonstration |
| python-dotenv | Environment variable management |

## Installation

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file using `.env.example` and
configure your IBM watsonx.ai credentials.

Open `storytelling.ipynb` and execute the cells.

## How It Works

1. The user provides a topic.
2. A structured prompt is constructed.
3. The Mistral LLM generates an educational story.
4. The generated text is passed to gTTS.
5. The audio is generated and saved as an MP3 file.

## Sample Output

[Listen to the generated story](outputs/generated_story.mp3)

## Key Learning Outcomes

- Generative AI pipeline design
- Foundation model integration
- Prompt engineering
- API authentication
- Text-to-speech integration
- Audio file handling
- Secure configuration management

## Future Enhancements

- Streamlit-based user interface
- Multilingual story generation
- Customisable story length and audience
- Voice and language selection
- Exception handling and logging
- Cloud deployment
