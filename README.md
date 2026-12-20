# Voice Analyser — Vocalytics

A Streamlit app for analysing recorded or uploaded speech: pitch, transcription, and speaking pace, presented in a dark, dashboard-style UI.

## Features

- **Record in the browser or upload audio** (`audio-recorder-streamlit`)
- **Pitch analysis** with librosa's PYIN algorithm — median fundamental frequency (F0) and a voice category (Deep Bass / Baritone / Tenor / Treble)
- **Speech transcription** via SpeechRecognition (Google Web Speech API)
- **Speaking pace** in words per minute, derived from the transcript and audio duration
- **Visualisations** with Plotly: audio waveform and pitch contour over time

## Tech stack

- Python, Streamlit
- librosa, NumPy, SciPy, SoundFile for audio processing
- SpeechRecognition + pydub for transcription
- Plotly for charts

## Running locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

`Voice_Analyser.ipynb` contains the exploratory notebook version of the analysis.

## About

Built by [Thirumurugan](https://github.com/ThiruMath) — Mathematics Subject Matter Expert (M.Sc. Mathematics) working at the intersection of education and data science (Python, SQL, ML, GenAI).
