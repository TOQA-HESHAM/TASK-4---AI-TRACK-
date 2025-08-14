# TASK-4---AI-TRACK-

Task: Building a Voice Chatbot

Objective

Convert the user's voice into text (STT) using Whisper, generate a reply in Arabic using Cohere, then convert the reply into Arabic speech and play it directly using gTTS + pygame. The final outcome is a two-way voice conversation (user ↔️ bot).

Architecture Overview

Record audio from the microphone (sounddevice / PyAudio)

Convert audio to text (Whisper + FFmpeg)

Generate Arabic response (Cohere Chat API)

Convert text to speech and play (gTTS → MP3 → pygame)

Requirements

Windows / macOS

Anaconda

Python 3.10 in a conda environment named voicebot

FFmpeg installed and added to the system PATH (check: ffmpeg -version)

Cohere account and valid API key

Creating the Environment & Installing Packages

Note: Run commands in Anaconda Prompt
conda create -n voicebot python=3.10 -y
conda activate voicebot

# Project dependencies
pip install whisper gTTS pygame sounddevice scipy cohere
# (Optional) Alternative for recording: PyAudio
pip install pyaudio



Installing FFmpeg (Quick Steps)

Download the full Windows build of FFmpeg

Extract it and add the path ...\ffmpeg\bin to the PATH environment variable

Open a new Terminal and test



Running the Project

Open Anaconda Prompt and activate the environment:

conda activate voicebot

Navigate to the project folder and run:
python main.py
