# Voice Virtual Assistant  🎤🤖🔊

This project demonstrates how to build a **real-time voice virtual assistant** using the [ElevenLabs Conversational AI API](https://elevenlabs.io/).  
It records your voice through the microphone, transcribes it, generates a response, converts it to speech, and plays the reply back to you — all in real time.

---

##  Features
- 🎙️ Record voice input using PyAudio
- 📝 Transcribe speech to text
- 🤖 Generate intelligent responses via ElevenLabs API
- 🗣️ Convert text response to speech
- 🔊 Play back the synthesized response immediately
- ⚙️ Customize assistant’s **system prompt** and **first message**

---

## Requirements
- **Python 3.11**
- Packages:
  - `python-dotenv==1.0.1`
  - `elevenlabs==1.54.0`
  - `elevenlabs[pyaudio]`

For Linux:
```bash
sudo apt install portaudio19-dev
