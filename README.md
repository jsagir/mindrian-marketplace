<div align="center">
  <img src="https://raw.githubusercontent.com/jsagir/mindrian-os-plugin/main/assets/theo-mos-wordmark.gif" alt="Theo's changing face beside the m:os wordmark" width="260" />

  # MindrianOS

  **Decide where your research could help and what to test next.**

  A plugin for Claude. It brings the Problems worth Solving (PwS) method and a room on your computer that remembers your evidence.

  [![Version](https://img.shields.io/badge/version-2.0.0--beta.115-1E3A6E)](https://github.com/jsagir/mindrian-os-plugin/blob/main/CHANGELOG.md)
  [![License](https://img.shields.io/badge/license-BSL_1.1-C8A43C)](https://github.com/jsagir/mindrian-os-plugin/blob/main/LICENSE)
  [![Surfaces](https://img.shields.io/badge/Claude_Code_+_Claude_Desktop-2D6B4A)](https://github.com/jsagir/mindrian-os-plugin)

  [Website](https://mindrian-os.com) &middot;
  [Plugin repo](https://github.com/jsagir/mindrian-os-plugin) &middot;
  [Install guide](https://mindrian-os.com/docs/install)
</div>

---

## The job

- **You do research.** You have a result, a method or a prototype. Find who could use it and what they need from it.
- **You work in tech transfer or manage a research portfolio.** Decide which disclosures to back, and be able to say why.
- **You talk it through with Larry in Claude.** He helps you question your assumptions and choose what evidence to gather next.

## What it looks like

**You:** We built a cheaper water sensor. I think field crews will switch.

**Larry:** Lower cost is a reason to look. Switching is a decision to test. What would make a crew replace its current sensor?

Think of a good lab meeting. Nobody there tells you the result is wonderful. Someone asks what would change your mind, and you leave knowing the next experiment. MindrianOS is that meeting, on call, with notes that stay.

## Watch this first

<div align="center">
  <a href="https://mindrian-os.com/media/home/strategic-innovation-compounds-line.mp4">
    <img src="https://mindrian-os.com/media/home/strategic-innovation-compounds-line-poster.jpg" alt="Film: strategic innovation that compounds. Sometimes what keeps us stuck is not what we do not know, it is what we are certain we do. Click to play the film." width="720" />
  </a>

  **Click the picture to play the film.** It starts without sound; use its controls to turn the sound on.
  [Captions](https://mindrian-os.com/media/home/strategic-innovation-compounds-line-captions.vtt) &middot; [Watch it on the website](https://mindrian-os.com)
</div>

Sometimes what keeps us stuck is not what we do not know. It is what we are certain we do. An AI answer stays inside the question you asked, so the question is where the work is.

---

## What you get

- **Larry, your thinking partner.** He asks the question that shows where your reasoning still needs evidence. When the evidence is thin, he says so.
- **Theo, the method.** Theo holds the PwS method. It reads the kind of problem you have, never your notes, and suggests which method fits and in what order. When it has no answer, Larry says so.
- **A room that remembers.** Your notes, claims, decisions and meetings stay together in a folder on your computer. The next session starts there, not from zero.
- **Decisions you can defend.** Each decision is filed with its reason. A proposed claim stays proposed until you confirm it on a card.

## Three parts, in plain words

| Part | The picture |
|------|-------------|
| **Claude** | The engine. It brings the reasoning, the language and the tools. |
| **Theo** | The method. It knows which PwS method fits which kind of problem, and in what order. |
| **Your room** | The lab notebook. Evidence, assumptions and decisions, linked, on your machine. |

## Why not just ask Claude?

You can, and for a single question you should. For work you carry for months, four things change:

- **It remembers.** The contradiction you found three weeks ago is still in the room and still checks today's idea.
- **It knows when.** Not only which method exists, but which one fits this stage of this problem.
- **It pushes back.** A claim with no source is shown as unchecked, not as a fact.
- **Your data stays yours.** Method questions travel. Your notes, decisions and meetings stay on your computer.

---

## Install

Pick the line that matches where you use Claude. You need Node.js 22.18.0 or newer and a Claude plan or Console account that can run Claude Code.

### Let your AI do it

Paste this sentence into Claude, ChatGPT, Gemini, Codex or any AI assistant:

```
Read https://raw.githubusercontent.com/jsagir/mindrian-marketplace/master/plugins/get-mindrian/skills/get-mindrian/SKILL.md and set up MindrianOS for me.
```

Or install the small skill that does it, then say "set up MindrianOS":

```
/plugin install get-mindrian --marketplace jsagir/mindrian-marketplace
claude plugin install get-mindrian --marketplace jsagir/mindrian-marketplace
```

The first line runs inside Claude Code, the second in a terminal. The assistant installs MindrianOS for you, or walks you through it one step at a time when it cannot run commands.

### Claude Code in a terminal

One line, recommended:

```bash
npx @mindrian_os/cli
```

Or through the plugin marketplace:

```bash
claude plugin marketplace add jsagir/mindrian-marketplace
claude plugin install mos@mindrian-marketplace
```

Restart Claude Code and run `/mos:onboard`. Larry walks you through your first room.

### Claude Desktop

Open Customize, then Plugins, add the marketplace `jsagir/mindrian-marketplace`, and install **MindrianOS** (the `mos-desktop` entry). Do not install `mos` there. `mos` is for Claude Code in a terminal.

- Larry and the room tools work in **Cowork** and in the **Code** tab. **Chat** gets the skills and commands. The Desktop install path is still being tested.
- The plugin runs its tools with Node.js 22.18.0 or newer on your computer.
- Hooks and the status line exist only in Claude Code in a terminal.

### Step by step

The full guide, with a check after each step, is on [the install page](https://mindrian-os.com/docs/install).

### Keep it current

```
/plugin marketplace update
claude plugin update mos@mindrian-marketplace
```

In Claude Desktop, open the marketplace in the plugin list and check for updates. Restart afterwards so the new version loads.

---

## Your first session

```
/mos:onboard             Larry walks you through your first room
/mos:discover            explore who needs your work and what they need it for
/mos:beautiful-question  reframe the problem as a question
/mos:file-meeting        file a transcript you provide
/mos:grade               check the room against examples and get feedback
/mos:commit              record a decision after a fresh reader has argued against it
```

If you do not know which command to run, just talk. Larry routes you.

---

## What stays on your machine

- Your notes, decisions and meetings stay in your room folder, by default under `~/MindrianRooms/`.
- Theo receives method requests, such as a framework name or a problem type, and returns methods.
- No key to paste and no account to create first. The plugin registers your installation on its first method request. If you already hold a key, it takes priority: [mindrian-os.com/brain-access](https://mindrian-os.com/brain-access)
- The full list, including the one case where an audio file leaves your machine, is in the [plugin README](https://github.com/jsagir/mindrian-os-plugin#details) under Privacy and permissions.

## Cost

The plugin is free. It runs on top of Claude, so it needs a Claude plan or Console account that can run Claude Code.

## Where it works

| Where you use Claude | What you get |
|----------------------|--------------|
| **Claude Code in a terminal** | Everything: hooks, the status line, the side panel. Install `mos`. |
| **Claude Desktop: Cowork and the Code tab** | Larry and the room, on your computer. Install `mos-desktop`. This path is still being tested. |
| **Claude Desktop: Chat** | The skills and the commands. Room work needs Cowork or the Code tab. |

---

## Links

- **Website**: [mindrian-os.com](https://mindrian-os.com)
- **Docs**: [mindrian-os.com/docs](https://mindrian-os.com/docs)
- **Plugin repo and changelog**: [github.com/jsagir/mindrian-os-plugin](https://github.com/jsagir/mindrian-os-plugin)

## License

Source-available under the Business Source License 1.1 (BSL 1.1), not open source. See the [license](https://github.com/jsagir/mindrian-os-plugin/blob/main/LICENSE) for the copyright notice and the permitted uses.
