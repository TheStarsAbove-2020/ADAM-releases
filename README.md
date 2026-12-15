# ADAM

**ADAM** (*Another Deterministic AI Model*) is a personal assistant for the Mac that runs **on your own computer**. You talk to it in plain English, by typing or by voice. It can answer questions, look things up, handle your mail, messages, calendar and files, and run longer tasks for you step by step, asking first before it does anything that matters.

**This repository holds only the installers.** ADAM's source code is private.

## Why ADAM exists

Most assistants send everything you say to a company's servers. ADAM was built on the opposite idea:

- **Your data stays yours.** The AI model runs on your Mac. Your chats, memory, accounts and files stay on your computer. Nothing is uploaded to train someone else's model.
- **It answers to you.** ADAM shows you what it is about to do, and anything risky waits for your Approve or Deny.
- **It's grounded, not guessed.** ADAM can search a built-in library of trusted sources (the Bible, classic theology and commentaries, and creation-science research) and cite where an answer came from instead of making one up.
- **It's free for everyday people.** Personal and nonprofit use costs nothing (see [License](#license)).

## What ADAM can do

**Chat and think**
- Holds a real conversation with replies that stream in as they're written, formatted with headings, lists, tables and code.
- Shows its reasoning when you want it ("Thought for …"), with adjustable thinking levels from quick to thorough.
- Keeps separate conversations you can come back to.
- Picks the right AI model for your Mac's memory automatically, and tells you if it had to use a smaller one.

**Do things for you**
- **Web:** searches the internet and reads pages for you.
- **Mail:** reads and sums up Gmail and iCloud mail and lets you know when something new arrives.
- **Messages:** reads iMessages, and can send to people you've approved.
- **Calendar and Notes:** checks your iCloud calendar and Apple Notes.
- **Files and documents:** finds, reads and writes files, including PDFs.
- **Terminal:** runs commands on your Mac. Destructive ones always need your approval, even in full-permission mode.
- **Missions:** takes on bigger jobs in steps (Understand → Plan → Act → Verify → Report) with a checklist you can follow.
- **Vision:** looks at screenshots and webcam frames (optional model).

**Remember and learn**
- Remembers facts about you and your preferences, and you can see and edit what it remembers.
- Keeps its own personality and notes, which it updates over time.
- Uses separate profiles, so each person on the Mac has their own settings and memory.

**Knowledge library**
- Looks up any Bible verse by reference from public-domain translations (KJV, ASV, Geneva, Douay-Rheims, Brenton's Septuagint, Westcott-Hort).
- Searches over a hundred classic books: Luther, Calvin, the Puritans, Westminster, Matthew Henry's commentary, Hebrew and Greek grammars and more.
- Searches more than a thousand articles from the *Creation Research Society Quarterly* (see [Copyright notices](#copyright-notices)).
- Answers by meaning, not just keywords, and names its sources.

**Voice**
- Reads replies aloud in a natural voice that runs offline on your Mac, starting while the reply is still being written.
- Says links, dates, times, phone numbers, tables and abbreviations the way a person would.
- Lets you choose from several voices and teach it how to pronounce names.

**Mac app and phone**
- Comes as a native Mac app with a menu-bar icon and a floating window on ⌃⌥Space that works over any app, even in full screen.
- Has a web page you can open on your iPhone on your home Wi-Fi and add to your Home Screen like an app.
- Shows approval requests as Mac notifications with Approve and Deny buttons.

## What ADAM can't do yet

ADAM is in **beta**: it works, but it's unfinished, and some things aren't ready. Being honest about them:

- **Apple silicon only.** It needs a Mac with an M1 chip or newer, macOS 14 or later, and at least 16 GB of memory (32 GB or more recommended).
- **The installer is a lighter build.** Some features currently only work in the developer setup, not from the installer:
  - talking to ADAM with your microphone (dictation),
  - the "Hey Adam" wake word,
  - controlling a real web browser (clicking and filling in pages),
  - the knowledge library itself (the Bible, books and CRS articles aren't included in the installer yet).
- **The first setup needs the internet.** ADAM downloads Ollama and an AI model (several gigabytes). After that, chatting works offline; web search, mail and similar features of course need a connection.
- **It isn't notarized by Apple yet.** macOS warns you the first time you open it (see [Install](#install)).
- **Using it from your phone takes some setup** (home Wi-Fi plus a certificate on the phone).
- **No Windows, Linux, Intel Mac or iPhone app.**
- **It's English only.**
- **It can make mistakes.** Like every AI, it can be wrong. Check anything important, and read approval requests before you approve them.

## What might come next

These are ideas being considered, **not promises or dates**:

- Microphone, wake word and the knowledge library in the installer.
- An installer signed and notarized by Apple, so there's no warning on first launch.
- Easier phone setup, straight from the Mac app.
- Passwords stored in the macOS Keychain.
- A wake word trained on more voices, for better accuracy.
- More sources in the knowledge library.

## Install

1. Download `ADAM-<version>.dmg` from [Releases](../../releases).
2. Open it and drag **ADAM** to Applications. If you're updating, replace the old copy; your settings and data are kept.
3. The first time, right-click **ADAM → Open → Open**. macOS asks only once.
4. The setup wizard installs Ollama and the right model for your Mac.

Each release lists the installer's SHA-256 so you can check your download:

```
shasum -a 256 ADAM-0.2-beta.dmg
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
