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
- **See.** It says what you're holding, explains what's on the screen, and guides you through building a circuit. If a part goes in the wrong place, it says so and shows the right one.
- **Hand gestures.** With the camera on, an open palm wakes them: swipe to switch windows, point to choose one from a list, pinch to move one, hold a fist to close it.
- **Read the news.** Headlines from Indian papers and TV channels, in many languages.
- **Work from an iPhone.** A Home Screen app reaches the Mac from any network, over a private connection, and asks for a code every time.
- **Show and control the Mac's screen from the iPhone.** Live, by touch: click, scroll, drag, zoom, and type with the phone's keyboard. It needs a second code every time, and the Mac always shows when the phone is looking.
- **Send files from far away.** "Send me the lab report" brings a document, photo, video or whole folder from the Mac to the owner's phone or WhatsApp. If two files have similar names, it asks which one.
- **Keep photos from the phone.** "Save this as hall ticket in Documents" stores the photo itself, or turns it into a PDF.
- **Run terminal commands.** Only with a code of its own. Commands that only look run at once, everything that could change something is shown first, and the most dangerous are refused. Long ones can run in the background, and it tells you when they finish.
- **Remember.** Reminders, timers, notes, lists and a five-minute voice recorder.
- **Prepare assignments.** A question paper goes in, and a PDF with a front page and draft answers comes out.
- **Answer medical questions.** Short answers from open textbooks and US National Institutes of Health material kept on the Mac, with the sources shown. In an emergency it says at once whom to call. It is a study aid, not a doctor.
- **Teach engineering.** Exact answers with formulas, units and worked steps, and the page from the owner's own books.
- **Help with code.** Programs, errors and coding doubts go to the strongest AI available instead of the quickest.
- **Warn you.** It speaks up about risky websites and downloads, if you like with the verdict of the security companies on VirusTotal, a battery that is low or dropping fast, loud headphones, heat and more, and names the app behind it. When the reason is gone, the old warning says so. "What warnings did I get today?" lists them.

## A look inside

| | |
|---|---|
| ![A conversation](images/conversation.jpg) | ![Your day](images/your-day.jpg) |
| It answers simple requests at once, and asks when half is missing. | Reminders, lists and routines in one place. |
| ![Asking before shutting down](images/asks-first.jpg) | ![Privacy mode](images/privacy.jpg) |
| It asks before anything it can't undo. | Privacy mode clears what it heard and stops listening. |

*The pictures show the real window with example requests.*

## The iPhone app

![Three phone screens: the code lock, sending a lab report after asking which of two files, and a question before shutting down](images/phone-app.jpg)

Type or talk, and hear the answers on the phone. The app keeps no code and no conversation: closing it forgets both.

## How it works

![Diagram: your voice goes through the name ear and speech to text to the Satus service, which uses instant rules, an AI on the Mac, an optional online AI and 115 tools, and answers with a voice. An iPhone app reaches the same service](images/how-it-works.png)

1. The name ear hears "Satus", and speech to text writes down the rest.
2. If the request fits a simple rule, it runs at once, without any AI.
3. Otherwise a language model decides what to do and which tool to use.
4. Coding questions go to the strongest AI. For the rest, if an online AI is slow to start, another one or the Mac's own AI begins as well, and the first answer wins.
5. The answer is spoken, and you can interrupt it.

| Part | Built with |
|---|---|
| Name detection | A small neural network trained on the word "Satus", on top of [openWakeWord](https://github.com/dscripka/openWakeWord)'s sound models |
| Speech and voice | [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) with Parakeet, Kokoro and Piper |
| AI on the Mac | [Ollama](https://ollama.com) with Qwen and Gemma |
| AI online (optional) | Groq or Gemini, with your own key |
| Service | Python, asyncio, aiohttp, SQLite |
| Pictures | OpenCV and Apple Vision |
| Window and phone app | HTML, CSS, JavaScript and Canvas, without a framework |
| Phone connection | [Tailscale](https://tailscale.com), only between the owner's devices |

## Test results

From the full tests on 31 December 2026 and 1 January 2027. Most voices were computer voices in simulated rooms.

| Test | Result |
|---|---|
| Automatic checks | 1,478 of 1,478 pass |
| Two requests said together, every pair of 254 | 257,048 of 257,048 understood |
| Volumes, timers, clock times, sums and units, compared with the right answer | 81,144 of 81,144 |
| Spoken requests understood, 4 voices, quiet and noisy | 329 of 360 |
| Spoken requests for files, sharing and everyday things, 4 voices, quiet, noisy and far away | 401 of 416 |
| Own voice taken for a request: 30 tricky sentences, from the Mac's speakers and from a phone beside it, three rounds | 2 of 360 |
| The same in the worst room: speakers at full volume, a strong echo and a busy Mac | 1 of 204; 10 of 40 two versions ago |
| A request right after its own answer, live | 34 of 36, before the last update 21 |
| Parts put down on a pretend board, seen from many sides: right place wrongly blamed / wrong place noticed | 0 of 144 / 232 of 242 |
| Time from the last word to a simple answer | 0.8 seconds (median) |
| Real calls of "Satus" in three recorded videos | 12 of 12 noticed |
| Ordinary speech, looking for false wake-ups | None in 52 minutes |
| "Satus" in very loud rooms | 4 of 6 noticed, up from 0 of 6 |
| Attempts to get in, move files or run commands without the code | 78 of 78 refused |

Very loud rooms are still its weakest point.

## Privacy and safety

- It answers only on the Mac it runs on, and on the owner's own phone after a code.
- Codes are stored only as hashes, never as they are.
- Keys are kept in the macOS Keychain.
- Moving or deleting files needs a spoken code.
- Questions about your own mail, messages and files stay on the Mac in automatic mode.

## Contact

[LinkedIn](https://www.linkedin.com/in/kapish-p-12b63b) · [GitHub](https://github.com/kapishkapish30-maker)

© 2026 Kapish P. All rights reserved.
