<<<<<<< HEAD
# AI Interview Evaluation Project

## Start the services

1. Install Docker Desktop or Docker Engine with Compose.
2. Edit `.env`; use `LLM_PROVIDER=mock` for an offline smoke test, or configure Ollama / an API provider.
3. Start the stack from this directory:

   ```powershell
   docker compose up --pull always --build -d
   ```

4. Open <http://localhost:3000>. Check service health at <http://localhost:8001/health> and <http://localhost:8002/health>.
5. Use the dashboard's manual pipeline form to test without audio hardware.

The first Whisper startup downloads model weights. `WHISPER_MODEL=base` may still require several GB of memory and a first-run download.

## Host audio capture

Run these commands from the project root in PowerShell:

```powershell
py -m venv .venv-audio
.\.venv-audio\Scripts\Activate.ps1
pip install -r .\01_Audio_Capture_and_Transcription\host_audio_client\requirements.txt
python .\01_Audio_Capture_and_Transcription\host_audio_client\audio_streamer.py --list-devices
python .\01_Audio_Capture_and_Transcription\host_audio_client\audio_streamer.py --mic-device <MIC_INDEX> --loopback-device <LOOPBACK_INDEX>
```

Set the loopback index to an OS-provided monitor, Stereo Mix, or virtual audio device. The host client captures independent microphone and system-input streams, applies an RMS voice-activity threshold, and posts WAV speech segments. Audio device indices and loopback support vary by operating system.

## Providers

- Ollama: set `LLM_PROVIDER=ollama`, configure `OLLAMA_MODEL`, run Ollama on the host, and pull that model.
- OpenAI, Gemini, or Hugging Face: set the provider and its API key in `.env`.
- Mock: set `LLM_PROVIDER=mock` for no-network functional tests.

Keep API keys in `.env`; do not bake secrets into container images or commit populated credentials.

## Operations

```powershell
docker compose ps
docker compose logs -f whisper-service
docker compose down
```
=======
# ai-interview-assistant
`git AI interview assistant` 
>>>>>>> 425ef67a38107cefd0c1a23e6d92a1aea510ba25
