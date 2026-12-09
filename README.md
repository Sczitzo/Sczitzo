<a href="https://sczitzo.github.io/Draftr/">
  <img src="assets/draftr-profile-banner.png" alt="Draftr: Free, 100% offline voice dictation and bot-free meeting notes for Windows built in pure Rust." width="100%" />
</a>

### Featured Project: [Draftr](https://github.com/Sczitzo/Draftr)

**[Download for Windows](https://github.com/Sczitzo/Draftr/releases/latest)** | **[Official Website](https://sczitzo.github.io/Draftr/)** | **[Source & Benchmarks](https://github.com/Sczitzo/Draftr)**

Draftr is a free, MIT open-source offline voice dictation and local writing app for 64-bit Windows 10 and 11. Hold **Right Ctrl** to dictate into any window, record bot-free meeting notes, transcribe audio files, and refine prompts locally without cloud subscriptions or a GPU.

- **Fast local CPU dictation:** `36 ms` median paste latency and `497.7 MB` active RAM on Windows 11 ([measured benchmarks](https://github.com/Sczitzo/Draftr/blob/main/tools/benchmark/README.md)).
- **Clipboard safe:** Preserves and restores your previous clipboard contents (`15/15` tested) and keeps blocked pastes in Recovery.
- **Bot-free meeting notes & file import:** Records mic and system audio locally via Windows WASAPI and transcribes WAV, MP3, M4A, FLAC, WMA, AAC, and MP4 tracks offline.
- **Local AI & automation:** Optional built-in local LLM, Ollama, or your own API key powers Prompt Lab, Rewrite text, Command Mode, and Ask Screen, alongside headless `draftr-cli.exe` and `Draftr.exe mcp`.
