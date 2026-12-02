# Mirror Me – Offline AI Twin

A private AI twin of you that runs **entirely on your phone**. Your memories, photos, voice clips and the AI brain itself never leave the device.

## What you need
- An Android phone with **Android 12 or newer** and an up-to-date **Chrome** (the AI uses WebGPU).
- 6 GB of RAM or more is best. 4 GB phones should stick to the "Tiny" model.
- Wi-Fi for the one-time model download (about 1–2.5 GB depending on the model).

## Put it online (GitHub Pages)
1. On GitHub (account `window369`), create a new public repository called `mirror-me`.
2. Upload all the files in this folder (`index.html`, `worker.js`, `sw.js`, `manifest.webmanifest`, the three `icon-*.png` files). Keep them at the top level, not in a subfolder.
3. Go to **Settings → Pages**, set Source to "Deploy from a branch", branch `main`, folder `/ (root)`, and save.
4. After a minute it will be live at **https://window369.github.io/mirror-me/**

## First run on your phone
1. Open the link in Chrome.
2. Enter your name, pick a model ("Small" is a good start) and tap **Download & start**. Stay on Wi-Fi until it reaches 100%.
3. Tap Chrome's ⋮ menu → **Install app** (or the Install button in the app). It now opens from your home screen like any app.
4. Test it: turn on airplane mode and chat. It should still work.

## Cloud boost (optional)
In **AI & backup → Cloud boost** you can connect a bigger online AI for sharper answers. You choose which features use it (Chat, Get smarter, Ideas, Write, Picking out facts). Everything is still stored only on your phone, but the ticked features send what's needed to that company while it answers. If there's no signal, the app falls back to the phone AI.

| Option | Cost | Where to get a key |
|---|---|---|
| **OpenRouter** (one key for Claude, ChatGPT, Gemini, DeepSeek, Grok and lots more) | Model `openrouter/free` costs nothing (rate limited); others need credit | openrouter.ai/settings/keys |
| **Google Gemini** | Free tier, no card | aistudio.google.com/apikey |
| **Claude** (Anthropic) | Pay as you go | console.anthropic.com |
| **ChatGPT** (OpenAI) | Pay as you go | platform.openai.com/api-keys |
| **DeepSeek** | Cheap, pay as you go | platform.deepseek.com |
| **Grok** (xAI) | Pay as you go | console.x.ai |
| **Other** | e.g. Ollama on your own PC at `http://PC-IP:11434/v1` | – |

Tips:
- Paste the key, tap **Load models**, pick one, **Save**, then **Test connection**.
- Some companies block apps that connect straight from a phone. If DeepSeek or Grok won't connect, use the same model through OpenRouter.
- Set a monthly spending limit on the provider's website.
- Your key is kept only on the phone and is never put in backup files.

## Backups
**AI & backup → Make backup file** saves one compressed `.mmz` file with everything in it. Keep a copy on your PC or a USB stick. **Restore from file** loads it on any phone. Restoring replaces what's currently on that phone.

## Putting it on the Google Play Store later
The app is already a proper installable web app (PWA), so it can be wrapped as a Play Store app (a "Trusted Web Activity"), the same way as TreasureSpotter:
1. Go to **https://www.pwabuilder.com**, enter your GitHub Pages link, and choose **Package for stores → Android**.
2. Download the package. It contains an `.aab` file (upload this to Play Console) and an `assetlinks.json` file.
3. `assetlinks.json` must be served from the **root** of your domain at `/.well-known/assetlinks.json`. A project site like `/mirror-me/` can't do that by itself, so either:
   - create a repo called `window369.github.io` and put the file at `.well-known/assetlinks.json` in it, or
   - use a custom domain for the app.
   Without it, the app still works, but shows a small address bar at the top.
4. In Play Console you'll need a privacy policy. A simple one is fine: "All data stays on your device. Nothing is collected or sent anywhere. The AI model is downloaded from Hugging Face on first use."
5. The AI model is downloaded inside the app on first launch, so the Play Store download stays tiny.

## Notes
- The AI models are downloaded from Hugging Face and the AI engine (WebLLM) from jsDelivr the first time only. After that, everything runs offline.
- Speech uses your phone's own text-to-speech voices. For an offline British voice: Android **Settings → Text-to-speech → Speech services by Google → Install voice data → English (UK)**.
- Smaller on-phone AI models are less clever than big online ones like Claude. Use **Get smarter** often, correct it with **Not me**, and rate ideas, and it will keep improving its notes about you.
