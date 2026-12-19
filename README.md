<div align="center">
  <img src="https://raw.githubusercontent.com/jsagir/mindrian-os-plugin/main/assets/theo-mos-wordmark.gif" alt="Theo's changing face beside the m:os wordmark" width="260" />

  # MindrianOS

  **When you have a result and do not yet know who needs it, MindrianOS helps you decide where it could help and what to test next.**

  [![Version](https://img.shields.io/badge/version-2.0.0--beta.117-1E3A6E)](https://github.com/jsagir/mindrian-os-plugin/blob/main/CHANGELOG.md)
  [![License](https://img.shields.io/badge/license-BSL_1.1-C8A43C)](https://github.com/jsagir/mindrian-os-plugin/blob/main/LICENSE)
  [![Surfaces](https://img.shields.io/badge/Claude_Code_+_Claude_Desktop-2D6B4A)](https://github.com/jsagir/mindrian-os-plugin)

  [Website](https://mindrian-os.com) &middot;
  [Plugin repo](https://github.com/jsagir/mindrian-os-plugin) &middot;
  [Install guide](https://mindrian-os.com/docs/install)
</div>

---

## Who it is for

- **You do research.** You have a result, a method or a prototype. You want to find who could use it and what they need from it.
- **You work in tech transfer or manage a research portfolio.** You decide which disclosures to back, and you need to say why.

In both cases you talk it through with Larry in Claude. He helps you question your assumptions and choose the next piece of evidence to gather.

## What it looks like

**You:** We built a cheaper water sensor. I think field crews will switch.

**Larry:** Lower cost is a reason to look. Switching is a decision to test. What would make a crew replace its current sensor?

Think of a good lab meeting. Nobody tells you the result is wonderful. Someone asks what would change your mind, and you leave knowing the next experiment. MindrianOS is that meeting, on call, with notes that stay.

[Watch the one-minute film](https://mindrian-os.com/media/home/strategic-innovation-compounds-line.mp4) ([captions](https://mindrian-os.com/media/home/strategic-innovation-compounds-line-captions.vtt)): sometimes what keeps us stuck is not what we do not know. It is what we are certain we do.

## What you get

- **Larry, your thinking partner.** He asks the question that shows where your reasoning still needs evidence. When the evidence is thin, he says so.
- **Theo, the method.** Theo holds the Problems worth Solving (PwS) method. It reads the kind of problem you have, never your notes, and suggests which method fits and in what order.
- **A room that remembers.** Your notes, claims, decisions and meetings stay together in a folder on your computer. The next session starts there, not from zero.
- **Decisions you can defend.** Each decision is filed with its reason. A proposed claim stays proposed until you confirm it on a card.

## Why not just ask Claude?

For a single question, do. For work you carry for months, four things change:

- **It remembers.** The contradiction you found three weeks ago is still in the room and still checks today's idea.
- **It knows when.** Not only which method exists, but which one fits this stage of this problem.
- **It pushes back.** A claim with no source shows as unchecked, not as a fact.
- **Your data stays yours.** Method questions travel. Your notes, decisions and meetings stay on your computer.

---

## Install

You need Node.js 22.18.0 or newer and a Claude plan or Console account that can run Claude Code.

**Let an assistant do it.** Paste this sentence into Claude, ChatGPT, Gemini, Codex or any AI assistant:

```
Read https://raw.githubusercontent.com/jsagir/mindrian-marketplace/master/plugins/get-mindrian/skills/get-mindrian/SKILL.md and set up MindrianOS for me.
```

An assistant that can run commands installs it. One that cannot walks you through it one step at a time. To keep that helper in Claude, install the small [get-mindrian](plugins/get-mindrian/README.md) plugin.

**Claude Code in a terminal.** One line:

```bash
npx @mindrian_os/cli
```

Or through this marketplace:

```bash
claude plugin marketplace add jsagir/mindrian-marketplace
claude plugin install mos@mindrian-marketplace
```

Restart Claude Code and run `/mos:ignite`. Larry starts your first room, or picks one up again.

**Claude Desktop.** Open Customize, then Plugins, add the marketplace `jsagir/mindrian-marketplace`, and install **MindrianOS** (the `mos-desktop` entry). Do not install `mos` there.

| Where you use Claude | What you get |
|----------------------|--------------|
| Claude Code in a terminal | Everything, including hooks and the status line. Install `mos`. |
| Claude Desktop: Cowork and the Code tab | Larry and the room, on your computer. Install `mos-desktop`. This path is still being tested. |
| Claude Desktop: Chat | The skills and the commands. Room work needs Cowork or the Code tab. |

**Keep it current.** Run `claude plugin update mos@mindrian-marketplace` (or `/plugin marketplace update` inside Claude Code), then restart. In Claude Desktop, check for updates in the plugin list. The full guide, with a check after each step, is on [the install page](https://mindrian-os.com/docs/install).

## Your first session

```
/mos:ignite              start a room, or pick one up again in a later session
/mos:discover            explore who needs your work and what they need it for
/mos:beautiful-question  reframe the problem as a question
/mos:file-meeting        file a transcript you provide
/mos:grade               check the room against examples and get feedback
/mos:commit              record a decision after a fresh reader argues against it
```

If you do not know which command to run, just talk. Larry routes you.

## What stays on your machine

- Your notes, decisions and meetings stay in your room folder, by default under `~/MindrianRooms/`.
- Theo receives method requests, such as a framework name or a problem type, and returns methods.
- No key to paste and no account to create first. The plugin registers your installation on its first method request. A key you already hold takes priority: [mindrian-os.com/brain-access](https://mindrian-os.com/brain-access)
- The full list, including the one case where an audio file leaves your machine, is in the [plugin README](https://github.com/jsagir/mindrian-os-plugin#details) under Privacy and permissions.

## Cost and license

The plugin is free. It runs on top of Claude, so it needs a Claude plan or Console account that can run Claude Code.

Source-available under the Business Source License 1.1 (BSL 1.1), not open source. See the [license](https://github.com/jsagir/mindrian-os-plugin/blob/main/LICENSE) for the copyright notice and the permitted uses.

**Links:** [mindrian-os.com](https://mindrian-os.com) &middot; [Docs](https://mindrian-os.com/docs) &middot; [Plugin repo and changelog](https://github.com/jsagir/mindrian-os-plugin)
