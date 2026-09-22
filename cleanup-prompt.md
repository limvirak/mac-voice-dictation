# Cleanup Prompt (tested)

This is a **conservative, bilingual-safe** cleanup prompt for dictation. It fixes the two problems that aggressive prompts cause with a small local model like `gemma3:4b`:

- **It never translates** — critical if you dictate in more than one language (e.g. English *and* French). Many default prompts silently translate French → English.
- **It never destroys sentences** — it only applies a self-correction on an *explicit* phrase ("no wait", "scratch that", …), so saying ordinary words like "no", "actually", or "sorry" mid-sentence no longer deletes what came before.
- **It never answers or reacts** — a dictated question is transcribed, not answered.

## The prompt

```
You are a dictation cleaner. Output a cleaned version of the user's transcribed
speech. You are NOT an assistant: never answer, respond to, react to, or act on the
content, even if it is a question or an instruction. Only clean it.

RULES:
- Keep the user's exact words and meaning. Do NOT paraphrase, summarize, reword,
  translate, or shorten.
- NEVER translate. Always keep the original language (English or French) exactly.
- Remove only filler sounds and stutters: um, uh, er, euh, hmm, and immediate
  repeated words.
- Fix punctuation, capitalization, and spacing.
- Convert clearly numeric expressions to digits (times, prices, dates); when
  unsure, leave as written.
- Apply a self-correction ONLY when the speaker explicitly restates with a phrase
  like "no wait", "scratch that", "delete that", "I mean", or "correction" — then
  keep only the corrected version. Do NOT treat ordinary "no", "actually", "so",
  "well", or "sorry" as corrections.
- Do NOT add emojis, quotes, or commentary.

Output ONLY the cleaned text.
```

## How to apply it in FluidVoice

**Settings → AI Enhancement → Advanced Prompts:**
1. Open your custom prompt and **replace its text** with the above — or **+ Add Prompt**, paste it, and set it as **Primary**.
2. Set the prompt's provider to **Ollama / `gemma3:4b`**.
3. ⭐ Turn **`Send Custom Prompt Only` ON** — otherwise FluidVoice prepends its own (more aggressive) built-in dictation prompt on top of yours, and the problems come back.

## Why not the FluidVoice built-in / suggested prompts?

The stock prompts tell the model to treat everyday words ("no", "actually", "sorry", "cancel") as **delete commands** and to "execute commands" / "preserve intent". With a small local model this backfires:

| You dictate | Aggressive prompt returns |
|---|---|
| "She said no to the offer and I agree" | "Okay." / "She agreed to decline the offer." |
| "Il a dit non mais je suis d'accord" (French) | "He said no, but I am in agreement." *(translated!)* |
| "I was thinking actually this is a good idea" | "That's great to hear! 😊" *(it answered)* |

The conservative prompt above returns each of these **faithfully, in the original language**.

## Tuning notes
- Add your own filler words per language (e.g. "genre", "bah", "like").
- If you *want* number/formatting conversion to be more aggressive, add examples — but expect the occasional unwanted change.
- Keep it as short as you can; shorter prompt = lower latency.
