# 🛡️ Scam Shield

**A private, on-device AI assistant that tells older adults whether a message is safe, suspicious or a scam, in plain words and before they click.**

*Ask first, click later.*

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-UI-FF4B4B?logo=streamlit&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-local%20LLM-000000)
![SQLite](https://img.shields.io/badge/SQLite-storage-003B57?logo=sqlite&logoColor=white)
![Runs offline](https://img.shields.io/badge/runs-100%25%20local-2E7D32)

> 🔒 The source code is private. This repository is a project showcase. **The code is available on request.** See [Contact](#contact).

---

## The problem

Many older adults get scam texts, emails and letters: fake deliveries, "your grandchild is in trouble", fake bank alerts. Often they feel too embarrassed to ask family whether a message is real. Scam Shield is the "ask first" step. A parent pastes a message or uploads a screenshot, and in seconds gets a calm verdict, the reason, and **one** clear next step. If the risk is high, or the app isn't sure, a family member is alerted.

## Screenshots

| Check a message | The verdict |
|---|---|
| ![Home screen: upload a screenshot or paste a message](images/app-home.png) | ![A fake delivery text flagged as a scam, with reasons, next step and danger meter](images/app-scam-result.png) |

*The example is a made-up "USPS redelivery fee" text. All demo messages, names and numbers are fake.*

## Features

- **Checks any message.** Paste text or upload a screenshot, photo, PDF or email.
- **Clear verdict.** A traffic light (safe, suspicious or scam) with the reason in plain words.
- **One next step.** Tells the person exactly what to do, and never to click, pay or share a code.
- **Family alert.** Lets a trusted family member know when something looks dangerous or uncertain.
- **Accessible.** Large text, calm wording, and a "Read it to me" button.
- **Private.** Everything runs on the user's own computer, and message text is never stored.

## Tech stack

| Area | Tools |
|---|---|
| Language | Python |
| UI | Streamlit |
| AI | Local LLM with Ollama, RAG |
| Input | OCR for screenshots and documents |
| Storage | SQLite |
| Integrations | Telegram, n8n, MCP |
| Testing | Unit tests |

## Limitations

- It judges words only, not images or QR codes.
- English only.
- It supports a decision but doesn't replace calling the bank or asking family.

## Future work

- [ ] Checks for images and QR codes
- [ ] More languages
- [ ] A mobile "Share → Check with Scam Shield" option

## Contact

The full source code is in a private repository. **It's available on request.** Open an issue on this repo or contact me through my GitHub profile.

---

© 2026. All rights reserved. Screenshots are shared for portfolio purposes only.
