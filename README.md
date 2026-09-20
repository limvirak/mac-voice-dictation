# 🎙️ Local Voice Dictation for macOS (Free & Offline)

A **free, fully local, offline** speech-to-text dictation setup for Apple Silicon Macs — hold a key, speak in **English or French**, and clean text appears at your cursor in any app. No cloud, no subscription, no data leaving your machine.

Built from open-source pieces:

| Layer | Tool | Job |
|---|---|---|
| **Dictation app** | [FluidVoice](https://github.com/altic-dev/Fluid-oss) (GPLv3) | Hotkey, mic capture, paste-at-cursor |
| **Speech-to-text** | Parakeet TDT v3 (Multilingual) | Transcribe voice → text (EN + FR) |
| **Text cleanup** | [Ollama](https://ollama.com) + a small local LLM | Fix punctuation, remove fillers, keep the language |

**Cost: $0.** Everything runs on-device.

---

## Why this stack?

There are several good local dictation tools in 2026. Here's why these were chosen:

**Model — Parakeet TDT v3 over Whisper:** Parakeet TDT v3 is fast (~80ms), accurate (~6.3% word error rate), and multilingual (covers ~25 European languages including French). Its transducer design stays silent during pauses instead of hallucinating text. (Whisper Large v3 Turbo is a fine alternative if you need ~100 languages or mix languages mid-sentence.)

**App — FluidVoice:** Free, open source, and installs as a prebuilt app (no Xcode build required). It supports Parakeet **and** Whisper, **and** lets you plug in a custom OpenAI-compatible AI provider — which is how we connect a local Ollama model for cleanup.

<details>
<summary>Alternatives considered</summary>

- **VoiceInk** — very polished, but the prebuilt app is paid ($29 one-time). It's open source (GPLv3) so you *can* build it from source for free, but that requires installing full Xcode (~15GB).
- **Handy** — free & open source, simple push-to-talk, but weaker built-in LLM cleanup.
- **FluidVoice** ✅ — free, prebuilt, Parakeet + Whisper + custom (Ollama) cleanup. Best balance.
</details>

---

## Requirements

- **Apple Silicon Mac** (M1 or newer)
- **macOS 15.0 (Sequoia) or later**
- [Homebrew](https://brew.sh)
- ~1 GB free disk for the speech model + a few GB for a local LLM

---

## Setup

### 1. Install FluidVoice and Ollama

```bash
brew install --cask fluidvoice
brew install ollama
```

### 2. Start Ollama and pull a small cleanup model

```bash
ollama pull gemma3:4b             # fast, multilingual, good at cleanup
```

> `gemma3:4b` is a good default (fast, low RAM). For heavier polish try `llama3.1:8b`.

**Make Ollama start automatically** (otherwise cleanup silently falls back to raw text after a reboot — see below):
- **Ollama desktop app:** click the menu-bar icon → Settings → enable **"Launch at login"**.
- **Homebrew-installed Ollama:** `brew services start ollama`.

### 3. Launch FluidVoice and grant permissions

Open FluidVoice, then approve (or set in **System Settings → Privacy & Security**):
- **Microphone** → FluidVoice
- **Accessibility** → FluidVoice *(lets it paste text at your cursor)*

### 4. Download the speech model

In FluidVoice → **Models**, download **Parakeet TDT v3 (Multilingual)**, set it active, and set language to **Auto** (handles English and French automatically).

### 5. Set a push-to-talk hotkey

FluidVoice → **Settings → Shortcut**:
- Set the mode to **Hold** (hold to record, release to stop).
- Pick a key — the **fn / 🌐 Globe key** works well, or **Right ⌥ Option**.

If you use the **fn key**, stop macOS from grabbing it:
- **System Settings → Keyboard → "Press 🌐 Globe key to" → Do Nothing**
- Check **Keyboard → Dictation** isn't also bound to fn.

### 6. Connect the local LLM cleanup ⭐

In FluidVoice, **AI Enhancement** has two separate tabs — **AI Providers** (which model runs) and **Advanced Prompts** (what instructions it runs). You set them up independently.

**a) Add Ollama as the provider** — FluidVoice → **Settings → AI Enhancement → AI Providers → Add Custom Provider**:

| Field | Value |
|---|---|
| Base URL | `http://localhost:11434/v1` |
| Model | `gemma3:4b` |
| API key | *(leave blank — local endpoint)* |

Set this Ollama provider as **Active**. It should show a ✓ "Verified" badge.

**b) Choose the prompt** — FluidVoice → **AI Enhancement → Advanced Prompts**.

## How the Ollama prompt works

Once Ollama is your active provider, **every prompt runs through it**. You have two options:

**Option 1 — just use the Built-in Default (recommended).**
The **Built-in Default** prompt already routes through your Ollama model and is comprehensive: it fixes punctuation, removes filler words, **preserves the input language (never translates)**, and handles self-corrections ("two no wait three" → "three"), number conversion, and emojis. For most people — including English + French dictation — **you don't need a custom prompt at all.** Just confirm the Built-in Default shows your Ollama provider + model underneath it.

**Option 2 — add your own custom prompt.**
Only if you want different behavior (e.g. app-specific tone, or a stripped-down prompt):

1. **Advanced Prompts → + Add Prompt**.
2. Paste the text from [`cleanup-prompt.md`](cleanup-prompt.md).
3. Make sure the prompt is set to use the **Ollama** provider + `gemma3:4b`.
4. Assign it as your **Primary** prompt (so your main hotkey uses it), or bind it to a specific app under **App Overrides**.
5. **`Send Custom Prompt Only` toggle:** leave **OFF** to run your prompt *on top of* FluidVoice's built-in dictation instructions (safest); turn **ON** to send *only* your prompt with nothing prepended (full control, but you lose the built-in cleanup rules).

> **Note on the built-in "Fluid-1" model:** FluidVoice's own local Fluid-1 model *locks its prompt* — you can't customize it. Custom prompts only work once you've switched the active provider to Ollama (or another custom provider), which step (a) does.

---

## Usage

1. Click into any text field (editor, chat, Mail, terminal).
2. **Hold** your hotkey, speak (English *or* French), release.
3. Parakeet transcribes → your local LLM cleans it up → text is pasted at your cursor.

---

## Verify the cleanup endpoint (optional)

Confirm Ollama's OpenAI-compatible endpoint works before wiring it into FluidVoice:

```bash
curl -s http://localhost:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gemma3:4b",
    "messages": [
      {"role":"system","content":"Fix punctuation and remove filler words. Always respond in the SAME language as the input. Output ONLY the cleaned text."},
      {"role":"user","content":"euh bonjour donc ceci est un test sans ponctuation merci"}
    ],
    "stream": false
  }'
```

Expected: clean French text with fillers removed, still in French.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Model shows "not downloaded" | Make sure you picked **Parakeet TDT v3** specifically (not Flash/v2). Click Download and let it finish. |
| Can't add a custom cleanup prompt | Switch the active provider off **Fluid-1** to your custom Ollama provider first — the built-in model locks its prompt. |
| Cleanup translates my text | Add *"Always respond in the SAME language as the input — never translate."* to the prompt. |
| Dictation works but text isn't cleaned up | Ollama isn't running. FluidVoice falls back to typing the **raw transcription** (a notification can warn you — enable *"Notify when AI Enhancement fails"*). Start Ollama, and set it to launch at login so it survives reboots. |
| fn key does nothing / triggers macOS dictation | Set **System Settings → Keyboard → Press 🌐 key to → Do Nothing**, and disable macOS Dictation's fn shortcut. |

---

## Credits

- [FluidVoice](https://github.com/altic-dev/Fluid-oss) — the dictation app
- [Ollama](https://ollama.com) — local LLM runtime
- Parakeet TDT (NVIDIA) — speech recognition model
- FluidAudio — the CoreML speech framework FluidVoice uses

## License

This guide is released under the [MIT License](LICENSE). The tools it uses have their own licenses.
