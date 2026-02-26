<div align="center" id = "top">
  <img alt="logo" height="200px" src="https://raw.githubusercontent.com/Mobile-Artificial-Intelligence/.github/main/assets/logo.svg">
</div>

# Mobile Artificial Intelligence

**Artificial Intelligence on the Edge** — Brisbane, Australia

We build free, open-source Android apps that run AI entirely on your device. No cloud. No subscription. No data leaving your hands.

---

## Why Edge AI?

Cloud AI is powerful, but it comes with trade-offs: latency, cost, and your data leaving your device. We build tools that bring modern AI models to mobile hardware, so your conversations and voice stay entirely yours — no server, no compromise.

- **Private** — no telemetry, no ads, no tracking
- **Offline** — works anywhere, no internet required
- **Open Source** — MIT licensed, community driven

---

## Projects

### [Maid](https://github.com/Mobile-Artificial-Intelligence/maid) — Mobile Artificial Intelligence Distribution

A fully-featured Android AI chat app. Run GGUF models locally via llama.cpp, or connect to remote providers using your own API key.

- Local inference via [llama.cpp](https://github.com/ggerganov/llama.cpp) — fully on-device, no internet needed
- Remote providers — Anthropic, DeepSeek, Mistral, Ollama, OpenAI
- One-tap model downloads from Hugging Face
- Conversation management — create, rename, export, and import chats
- Customisable generation parameters and system prompts
- Voice output via Maise integration
- Optional account sync via Supabase
- Material You theming — light and dark

### [Maise](https://github.com/Mobile-Artificial-Intelligence/maise) — Mobile Artificial Intelligence Speech Engine

An on-device Android text-to-speech engine with 40+ voices across 9 languages, powered by ONNX Runtime.

- Implements the standard Android `TextToSpeech` API — works system-wide with any app
- Two neural TTS engines: [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M) and Kitten TTS
- Languages: English (US/UK), German, French, Greek, Italian, Japanese, Portuguese, Chinese
- Streaming playback — audio starts before synthesis completes
- 24 kHz mono 16-bit PCM output

---

## Website

[mobile-artificial-intelligence.com](https://mobile-artificial-intelligence.com)
