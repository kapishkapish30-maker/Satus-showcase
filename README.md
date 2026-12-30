# Satus

**A JARVIS-style voice assistant for the Mac.** Say its name, ask for something, and it answers out loud or does it.

**Created by Kapish P**

![Satus answering typed requests](images/demo.gif)

Satus works **offline**, with the hearing, the voice and the AI all on the Mac. With a key for an online AI, it answers faster and better.

This repository shows what Satus is and how it works. The source code is private.

## What it can do

- **Talk naturally.** Say "Satus" once, then keep talking until you say "Thank you, Satus" or "Nanri, Satus".
- **Control the Mac.** Apps, volume, brightness, music, calls, messages, windows and files.
- **Hear its name in noise.** A small neural network listens for one word only, even with a television on.
- **See.** It says what you're holding, explains what's on the screen, and guides you through building a circuit.
- **Read the news.** Headlines from Indian papers and TV channels, in many languages.
- **Remember.** Reminders, timers, notes, lists and a five-minute voice recorder.
- **Prepare assignments.** A question paper goes in, and a PDF with a front page and draft answers comes out.
- **Warn you.** It speaks up about risky websites, a low battery and more.

## A look inside

| | |
|---|---|
| ![A conversation](images/conversation.jpg) | ![Your day](images/your-day.jpg) |
| It answers simple requests at once, and asks when half is missing. | Reminders, lists and routines in one place. |
| ![Asking before shutting down](images/asks-first.jpg) | ![Privacy mode](images/privacy.jpg) |
| It asks before anything it can't undo. | Privacy mode clears what it heard and stops listening. |

*The pictures show the real window with example requests.*

## How it works

![Diagram: your voice goes through the name ear and speech to text to the Satus service, which uses instant rules, an AI on the Mac, an optional online AI and 114 tools, and answers with a voice](images/how-it-works.png)

1. The name ear hears "Satus", and speech to text writes down the rest.
2. If the request fits a simple rule, it runs at once, without any AI.
3. Otherwise a language model decides what to do and which tool to use.
4. The answer is spoken, and you can interrupt it.

| Part | Built with |
|---|---|
| Name detection | A small neural network trained on the word "Satus", on top of [openWakeWord](https://github.com/dscripka/openWakeWord)'s sound models |
| Speech and voice | [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) with Parakeet, Kokoro and Piper |
| AI on the Mac | [Ollama](https://ollama.com) with Qwen and Gemma |
| AI online (optional) | Groq or Gemini, with your own key |
| Service | Python, asyncio, aiohttp, SQLite |
| Pictures | OpenCV and Apple Vision |
| Window | HTML, CSS, JavaScript and Canvas, without a framework |

## Test results

From the full test on 30 December 2026. Most voices were computer voices in simulated rooms.

| Test | Result |
|---|---|
| Automatic checks | 771 of 771 pass |
| Real calls of "Satus" in three recorded videos | 12 of 12 noticed |
| Ordinary speech, looking for false wake-ups | None in 52 minutes |
| "Satus" in very loud rooms | 4 of 6 noticed, up from 0 of 6 |
| Attempts to get in or move files without the code | 40 of 40 refused |

Very loud rooms are still its weakest point.

## Privacy and safety

- It answers only on the computer it runs on.
- Keys are kept in the macOS Keychain.
- Moving or deleting files needs a spoken code.
- Questions about your own mail, messages and files stay on the Mac in automatic mode.

## Contact

[LinkedIn](https://www.linkedin.com/in/kapish-p-12b63b) · [GitHub](https://github.com/kapishkapish30-maker)

© 2026 Kapish P. All rights reserved.
