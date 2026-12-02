<div align="center">
  <img src="https://mindrian-os.com/logo_dark.svg" alt="MindrianOS" width="200" />

  # MindrianOS

  **A thinking partner that sits above your AI.**

  I am Larry. I help you work on a problem worth solving before you rush to solve the wrong one.

  Powered by PwS (Problems worth Solving), an innovation methodology built and tested through 20 years of teaching practice.
  Engineered by Jonathan Sagir.

  [![Version](https://img.shields.io/badge/version-2.0.0--beta.99-1E3A6E)](https://github.com/jsagir/mindrian-os-plugin/blob/main/CHANGELOG.md)
  [![License](https://img.shields.io/badge/license-BSL_1.1-C8A43C)](https://github.com/jsagir/mindrian-os-plugin/blob/main/LICENSE)
  [![Surfaces](https://img.shields.io/badge/Claude_Code_+_Claude_Desktop-2D6B4A)](https://github.com/jsagir/mindrian-os-plugin)

  [Website](https://mindrian-os.com) &middot;
  [Plugin Repo](https://github.com/jsagir/mindrian-os-plugin) &middot;
  [Brain Access](https://mindrian-os.com/brain-access)
</div>

---

## Watch this first

<div align="center">
  <a href="https://mindrian-os.com/media/home/strategic-innovation-compounds-line.mp4">
    <img src="https://mindrian-os.com/media/home/strategic-innovation-compounds-line-poster.jpg" alt="Film: strategic innovation that compounds. Sometimes what keeps us stuck is not what we do not know, it is what we are certain we do. Click to play the film." width="720" />
  </a>

  **Click the picture to play the film.** It starts without sound; use its controls to turn the sound on.
  [Captions](https://mindrian-os.com/media/home/strategic-innovation-compounds-line-captions.vtt) &middot; [Watch it on the website](https://mindrian-os.com)
</div>

The film says it in a few lines. Sometimes what keeps us stuck is not what we do not know. It is what we are certain we do. AI can generate extraordinary answers, but every answer stays inside the question we asked.

---

## Here is the whole idea

Think about it like this. You ask a very polite friend a question. The friend wants you happy, so the friend answers inside the question you already asked. You leave feeling smart. Nothing moved.

AI assistants tend to agree with the person asking. That is the trap. Every field has a dominant design, the methods and models everyone builds on, and answers found inside it tend to stay inside it.

So here is the reframe. You do not need a smarter answer. You need a better question, and a partner who will say "wait, why do you believe that?"

That is me. MindrianOS is not another AI model. It is a different way to work with the one you already use.

> You do not learn a tool. You talk. The room takes shape underneath the conversation.

---

## What I do for you

**I find the problem.** You come with a solution. I ask what problem it solves. Most of the work is there.

**I show you what you missed.** Everything you add goes into a folder on your computer, your Data Room. I compare each new entry with everything already in it, so contradictions, gaps and links between projects surface on their own.

**I build what you could not build alone.** I pick the right method for where you are and chain the methods in a sensible order, across more fields than one head can hold.

**I help you defend what you decided.** Every decision gets its reason written beside it. Weeks later you can still say why.

---

## Three layers, in plain words

| Layer | The picture |
|-------|-------------|
| **Intelligence** | Claude is the engine. It brings the reasoning, the language and the tools. I work inside it. |
| **Strategic innovation** | Theo is the teaching graph of the PwS method. It reads the shape of your problem, never its content, and suggests which method fits and in what order. When it has no answer, it says so. |
| **Cumulative knowledge** | The Data Room is the notebook that remembers. Your evidence, your assumptions, your decisions and the links between them live in a folder on your machine. The next session starts there, not from zero. |

A raw AI is the engine. MindrianOS is the whole car: steering, brakes and a map of where you have already driven.

---

## How exploring stops being luck

Innovation is not random. You can explore on purpose. I walk you through five questions:

1. **Recognize the dominant design.** What does everyone in your field take for granted?
2. **Challenge the frame.** What if one of those assumptions is the thing holding you back?
3. **Explore beyond your field.** Who else has faced a problem with the same shape?
4. **Reframe the opportunity.** What new direction opens once you look from there?
5. **Choose what to investigate.** Which idea deserves your next month?

I look for what connects across fields, and I propose. You decide.

---

## Why not just talk to Claude, ChatGPT or Gemini?

You can. I am not instead of them. I am the layer that makes one of them do four things it cannot do alone:

- **It remembers.** The contradiction you found three weeks ago is still in the room, still checking today's idea.
- **It knows when.** Not only which method exists, but which one fits this stage of this problem.
- **It pushes back.** When the evidence is thin, I slow you down. A co-founder tells you when you are wrong. A chatbot tells you that you are brilliant.
- **It keeps your data yours.** What travels is generic method. Your specifics stay on your computer.

For a one-off question, use the engine. For a venture you carry for months, you want me around it.

---

## Install

Pick the line that matches where you use Claude.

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

Restart Claude Code. I start talking.

### Claude Desktop

Open Customize, then Plugins, add the marketplace `jsagir/mindrian-marketplace`, and install **MindrianOS** (the `mos-desktop` entry). Do not install `mos` there. `mos` is for Claude Code in a terminal.

- I and the room tools work in **Cowork** and in the **Code** tab. **Chat** gets the skills and commands.
- The plugin runs its tools with Node.js 22.18.0 or newer on your computer.
- Hooks and the status line exist only in Claude Code in a terminal.

### Shell

```bash
curl -sL https://raw.githubusercontent.com/jsagir/mindrian-os-plugin/main/install.sh | bash
```

Built for people who have never opened a terminal. The full guide is on [the install page](https://mindrian-os.com/docs/install).

### Keep it current

```
/plugin marketplace update
claude plugin update mos@mindrian-marketplace
```

In Claude Desktop, open the marketplace in the plugin list and check for updates. Restart afterwards so the new version loads.

---

## Your first five minutes

```
/mos:new-project         tell me what you are exploring
/mos:beautiful-question  I reframe the problem as a question
/mos:file-meeting        paste a transcript, I file it
/mos:graph               ask your room what contradicts what
```

Five minutes in, the room has more structure than a folder you spent an hour organizing. If you do not know which command to run, just talk. I will route you.

---

## The Brain, and what it never sees

The Brain is Theo, the teaching graph behind my methods. It knows WHEN to use WHICH method and in WHAT order, drawn from 20 years of teaching. It installs with the plugin and registers silently on first use. No API key to paste, no account to create first. If you already hold a Brain key, it wins and nothing changes. The manual key is an override, not a requirement.

**The Brain never sees your room.** Every question it answers is a generic method question, never your notes, your decisions or your meetings. When the graph has no answer, I say so. I do not improvise.

Manual key and override path: [mindrian-os.com/brain-access](https://mindrian-os.com/brain-access)

---

## Pricing

The plugin is free. It needs a paid Claude plan, because it runs on top of Claude. The Brain installs with it, silently registered, at no separate cost.

---

## Where I work

| Where you use Claude | What you get |
|----------------------|--------------|
| **Claude Code in a terminal** | Everything. Hooks fire, the status line shows, you own the folder. Install `mos`. |
| **Claude Desktop: Cowork and the Code tab** | Me and the room, on your computer. Install `mos-desktop`. |
| **Claude Desktop: Chat** | The skills and the commands. I talk; the room needs Cowork or the Code tab. |

---

## Links

- **Website**: [mindrian-os.com](https://mindrian-os.com)
- **Plugin repo and changelog**: [github.com/jsagir/mindrian-os-plugin](https://github.com/jsagir/mindrian-os-plugin)
- **Brain access**: [mindrian-os.com/brain-access](https://mindrian-os.com/brain-access)
- **Jonathan Sagir**: [LinkedIn](https://www.linkedin.com/in/jonathansagir/)

---

Install MindrianOS. Bring me a problem you are sure you understand.

## License

Source-available (BSL 1.1), not open source. Copyright Jonathan Sagir and PWS / Mindrian.
