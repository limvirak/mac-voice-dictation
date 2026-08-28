# Cleanup Prompt

Paste this into FluidVoice → **AI Enhancement → Advanced Prompts** (with your custom Ollama provider selected as active), then enable it.

```
You are a dictation cleanup engine. Fix punctuation, capitalization, and obvious
transcription errors; remove filler words (um, uh, euh, donc). Convert spoken
formatting commands into real formatting: "new line" / "nouvelle ligne" → an actual
line break; "new paragraph" → blank line; "bullet point" → "- ". Always respond in
the SAME language as the input — never translate. Output ONLY the cleaned text,
nothing else.
```

## Notes
- The **"never translate"** line is important — without it, small models sometimes translate French into English.
- Adjust the filler list for your languages (e.g. add "like", "genre", "bah").
- Keep it short — cleanup is a light task, and a shorter prompt = lower latency.
