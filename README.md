# ADAM

**ADAM** (*Another Deterministic AI Model*) is an AI assistant for **creation science** that runs **on your own Mac**. Ask it about Genesis, the Flood, geology, the fossil record, biology or the age of the earth, and it answers from creation-science research and Scripture, naming its sources. It is also a full personal assistant: it can look things up, handle your mail, messages, calendar and files, and run longer tasks step by step, asking first before it does anything that matters.

**This repository holds only the installers.** ADAM's source code is private.

## Why ADAM exists

ADAM's focus is **creation science**. Most AI assistants are trained on the internet and repeat whatever it says most often, so a question about origins usually gets one side of the story, or an answer that sounds sure but has no source behind it. ADAM is built to do better:

- **Creation science first.** ADAM searches peer-reviewed creation research, more than a thousand articles from the *Creation Research Society Quarterly*, along with the Bible and classic works of theology. It answers from those sources and tells you which article, verse or book an answer came from, so you can check it yourself.
- **For learning and research.** It's made for students, teachers, homeschool families, pastors, researchers and anyone curious about origins who wants to dig into the evidence and the arguments.
- **Your data stays yours.** The AI model runs on your Mac. Your questions, chats, memory and files stay on your computer, and nothing is uploaded to train someone else's model.
- **It answers to you.** ADAM shows you what it is about to do, and anything risky waits for your Approve or Deny.
- **It's free for everyday people.** Personal and nonprofit use costs nothing (see [License](#license)).

## What ADAM can do

**Chat and think**
- Holds a real conversation with replies that stream in as they're written, formatted with headings, lists, tables and code.
- Shows its reasoning when you want it ("Thought for …"), with adjustable thinking levels from quick to thorough.
- Keeps separate conversations you can come back to.
- Picks the right AI model for your Mac's memory automatically, and tells you if it had to use a smaller one. You can also choose the model yourself, right in the chat.
- Takes pictures and audio clips you attach (📎, or drag and drop in the Mac app), and looks at or listens to them before it answers.
- **Shows you pictures:** ask "show me a screenshot", "show me a picture of a trilobite" or "what does Archaeopteryx look like?" and the pictures appear under the reply, with the photographer's credit and a link to the source. Click one to see it full size.

**Do things for you**
- **Web:** searches the internet and reads pages for you.
- **Mail:** reads and sums up Gmail and iCloud mail and lets you know when something new arrives.
- **Messages:** reads iMessages, and can send to people you've approved.
- **Calendar and Notes:** checks your iCloud calendar and Apple Notes.
- **Files and documents:** finds, reads and writes files, including PDFs.
- **Terminal:** runs commands on your Mac. Destructive ones always need your approval, even in full-permission mode.
- **Missions:** takes on bigger jobs in steps (Understand → Plan → Act → Verify → Report) with a checklist you can follow.
- **Vision:** looks at screenshots and webcam frames, and finds pictures on Wikimedia Commons and Openverse.

**Remember and learn**
- Remembers facts about you and your preferences, and you can see and edit what it remembers.
- Keeps its own personality and notes, which it updates over time.
- Uses separate profiles, so each person on the Mac has their own settings and memory.

**Creation-science knowledge library**
- Searches more than a thousand articles from the *Creation Research Society Quarterly* on geology, the Flood, biology, genetics, astronomy, fossils and more (see [Copyright notices](#copyright-notices)).
- Looks up any Bible verse by reference from public-domain translations (KJV, ASV, Geneva, Douay-Rheims, Brenton's Septuagint, Westcott-Hort).
- Searches over a hundred classic books: Luther, Calvin, the Puritans, Westminster, Matthew Henry's commentary, Hebrew and Greek grammars and more.
- Answers by meaning, not just keywords, and names its sources.

**Voice**
- Understands your speech offline, with a choice of speech engines to suit your Mac: Parakeet v3 (2.5 GB, the most accurate, 25 languages), Parakeet v3 Compact (488 MB, the same model, runs on the processor), Parakeet Light (104 MB, English) or Moonshine Tiny (30 MB, English, best in a quiet room). It tells you which one is really listening.
- Reads replies aloud in a natural voice that runs offline on your Mac, starting while the reply is still being written.
- Says links, dates, times, phone numbers, tables and abbreviations the way a person would.
- Lets you choose from several voices and teach it how to pronounce names.

**Mac app and phone**
- Sets itself up: a first-run walk-through checks your Mac, lets you pick the brain, voice and extras (each with its full size), installs everything, including Ollama if it's missing, and shows the progress of each piece.
- Comes as a native Mac app with a menu-bar icon and a floating window on ⌃⌥Space that works over any app, even in full screen.
- Has a web page you can open on your iPhone on your home Wi-Fi and add to your Home Screen like an app.
- Shows approval requests as Mac notifications with Approve and Deny buttons.

## What ADAM can't do yet

ADAM is in **beta**: it works, but it's unfinished, and some things aren't ready. Being honest about them:

- **Apple silicon only.** It needs a Mac with an M1 chip or newer, macOS 14 or later, and 16 GB of memory or more (24 GB or more recommended). Under 24 GB the brain is a small all-in-one model, LFM3-Omni, by default; that setup is newer and less tested. Qwen 3.5 9B can still be picked from 16 GB, but it's tight.
- **The installer is a lighter build.** Some features currently only work in the developer setup, not from the installer:
  - dictation in the web page: the Mac app's dictation works without anything extra, but the browser records in a format that needs ffmpeg, which isn't included (`brew install ffmpeg` adds it),
  - the "Hey Adam" wake word,
  - controlling a real web browser (clicking and filling in pages),
  - the knowledge library itself (the Bible, books and CRS articles aren't included in the installer yet).
- **The first setup needs the internet.** ADAM downloads Ollama (if you don't have it) and the AI models you pick (several gigabytes in total). After that, chatting works offline; web search, mail and similar features of course need a connection.
- **It isn't notarized by Apple yet.** macOS warns you the first time you open it (see [Install](#install)).
- **Using it from your phone takes some setup** (home Wi-Fi plus a certificate on the phone).
- **No Windows, Linux, Intel Mac or iPhone app.**
- **It's English only.**
- **It can make mistakes.** Like every AI, it can be wrong. Check anything important, and read approval requests before you approve them.

## What might come next

These are ideas being considered, **not promises or dates**:

- The wake word and the knowledge library in the installer.
- An installer signed and notarized by Apple, so there's no warning on first launch.
- Easier phone setup, straight from the Mac app.
- Passwords stored in the macOS Keychain.
- A wake word trained on more voices, for better accuracy.
- More creation-science sources in the knowledge library, and better ways to explore them (for example by topic or author).

## Install

1. Download `ADAM-<version>.dmg` from [Releases](../../releases).
2. Open it and drag **ADAM** to Applications. If you're updating, replace the old copy; your settings and data are kept.
3. The first time, right-click **ADAM → Open → Open**. macOS asks only once.
4. The setup walk-through starts. It checks for **Ollama**, the free app that runs ADAM's models. If it's missing, click **Install Ollama for me**, or follow the three steps it shows to install it yourself from [ollama.com](https://ollama.com/download). Then pick your brain, voice and extras, and ADAM installs them.

Each release lists the installer's SHA-256 so you can check your download:

```
shasum -a 256 ADAM-0.4.5-beta.dmg
```

## License

ADAM is **not open source**. © 2026 Andrew Hoorelbek, all rights reserved, under the [ADAM License 2.1](LICENSE), which is also included in each installer as License.txt.

- Free for personal and nonprofit use, during the beta and after it. A version you got for free stays free for you; later versions may come under different terms.
- You may change ADAM for your own use on your own devices.
- Business use, and sharing copies or changes (including uploading them elsewhere), need written permission.

Forking this repository on GitHub does not grant any rights beyond those in the license.

## Copyright notices

- **Creation Research Society articles:** all articles from the *Creation Research Society Quarterly* are copyright © the Creation Research Society (CRS) and are used with permission. They are not covered by the ADAM License and may not be copied or shared from ADAM. For permission to use them, contact the Creation Research Society.
- **Bible translations and classic books** in the knowledge library are public-domain texts.
- **Other components** ADAM uses (such as Ollama, the AI models and Python) belong to their owners and come under their own licenses.

## Contact

Permission requests, questions, or interest in contributing (by invitation): astrocreationistjob38.31@gmail.com
