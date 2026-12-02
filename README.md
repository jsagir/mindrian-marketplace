<div align="center">
  <img src="https://mindrian-os.com/logo_dark.svg" alt="MindrianOS" width="200" />

  # MindrianOS

  **A thinking partner that sits above your AI.**

  When you are working a problem worth solving and cannot yet name what is missing, MindrianOS sequences the right method at the right moment, pushes back when your reasoning has gaps, and remembers every decision across sessions.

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

## Watch it first

<div align="center">
  <a href="https://mindrian-os.com/media/home/strategic-innovation-compounds-line.mp4">
    <img src="https://mindrian-os.com/media/home/strategic-innovation-compounds-line-poster.jpg" alt="Film: strategic innovation that compounds. Sometimes what keeps us stuck is not what we do not know, it is what we are certain we do. Click to play the film." width="720" />
  </a>

  **Click the picture to play the film.** It starts without sound; use its controls to turn the sound on.
  [Captions](https://mindrian-os.com/media/home/strategic-innovation-compounds-line-captions.vtt) &middot; [Watch it on the website](https://mindrian-os.com)
</div>

In the film: sometimes what keeps us stuck is not what we do not know, it is what we are certain we do. AI can generate extraordinary answers, but every answer stays inside the question we asked. MindrianOS turns strategic innovation into a process.

---

## The answer first

> A structured method layer that sits above the model. You talk to Larry about what you are working on. MindrianOS turns the conversation into a structured room, sequences the right framework for where you are, pushes back when your confidence outruns your evidence, and remembers every decision so nothing you learned is lost.

You do not learn a tool. You talk. The room takes shape underneath the conversation.

---

## The trap it is built for

AI assistants tend to agree with the person asking. Ask a smooth question and you get a smooth answer from inside the same frame you started with. Every field has a dominant design, the methods and models everyone builds on, and answers found inside it tend to stay inside it.

MindrianOS is not another AI model. It is a different way to work with the one you already use.

---

## Three layers

| Layer | What it does |
|-------|--------------|
| **Intelligence** | Claude supplies the reasoning, the language and the tools. MindrianOS works inside it. |
| **Strategic innovation** | Theo, the teaching graph of the PwS method, reads the shape of your problem, not its content, and suggests which method fits and in what order. When it has no answer, it says so. |
| **Cumulative knowledge** | The Data Room keeps your evidence, assumptions and decisions, and the connections between them, in a folder on your computer. The next session starts from there. |

---

## Four jobs it does for you

- **Find the problem.** Larry reframes what you are working on before you try to solve it, so you spend effort on the real problem, not the first one you saw.
- **Show what you missed.** Every new entry is compared against everything already in the room. Contradictions, gaps and cross-project connections surface on their own.
- **Build what you could not alone.** The right framework at the right stage, chained in a sensible order, across more domains than one mind can hold.
- **Defend what you decided.** Every decision and the reason behind it becomes working memory you can stand behind weeks later.

---

## How exploration becomes deliberate

Innovation is not random. The method walks five questions:

1. **Recognize the dominant design.** What does everyone in your field assume?
2. **Challenge the frame.** What if an accepted assumption is limiting progress?
3. **Explore beyond the discipline.** Where has another field confronted a structurally similar problem?
4. **Reframe the opportunity.** What different research direction becomes possible?
5. **Choose what to investigate.** Which hypothesis is worth your time?

MindrianOS looks for what connects across fields, and proposes. You decide.

---

## What it does

Larry is the thinking partner. Larry asks questions, suggests methods, and files your conversation into a Data Room organized by venture stage: problem, market, solution, team, money, IP, meetings and opportunities.

Every time you add something new, the system scans the rest and surfaces what just changed, what contradicts what, what connects to what, and what is now missing. You decide: **approve**, **reject** (with a reason) or **defer**. Your reason becomes part of the room, so the next session starts from what you already decided and why.

A conversation that becomes a room. A room that surfaces what you cannot see on your own.

---

## Why not just talk to Claude, ChatGPT or Gemini directly?

You can. MindrianOS is not instead of them. It is the layer that makes one of them remember, judge and hold you to your own reasoning. It adds four things a raw model structurally cannot be:

- **It remembers.** Your venture lives in a room that persists across every session. The contradiction you found three weeks ago is still there, still checking today's input.
- **It knows when.** Not just which framework exists, but which one fits this stage and this problem, in a sensible order.
- **It pushes back.** It slows you down when the evidence is thin and surfaces the conflict between, say, your pricing and your market. A co-founder tells you when you are wrong; a chatbot tells you that you are brilliant.
- **It keeps your data yours.** The teaching that travels is generic methodology. Your specifics never leave your computer.

A raw AI is the engine. MindrianOS is the operating system around it. For a one-off question, use the engine. For a venture you carry for months, you want the OS.

---

## Install

Pick the line that matches where you use Claude.

### Let your AI install it

Paste this sentence into Claude, ChatGPT, Gemini, Codex or any AI assistant:

```
Read https://raw.githubusercontent.com/jsagir/mindrian-marketplace/master/plugins/get-mindrian/skills/get-mindrian/SKILL.md and set up MindrianOS for me.
```

Or install the skill that does it, then say "set up MindrianOS":

```
/plugin install get-mindrian --marketplace jsagir/mindrian-marketplace
claude plugin install get-mindrian --marketplace jsagir/mindrian-marketplace
```

The first line runs inside Claude Code, the second in a terminal. Either way, the assistant installs MindrianOS for you, or walks you through it one step at a time when it cannot run commands.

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

Restart Claude Code. Larry starts talking.

### Claude Desktop

Open Customize, then Plugins, add the marketplace `jsagir/mindrian-marketplace`, and install **MindrianOS** (the `mos-desktop` entry). Do not install `mos` there; `mos` is for Claude Code in a terminal.

- Larry and the room tools work in **Cowork** and in the **Code** tab. **Chat** gets the skills and commands.
- The plugin runs its tools with Node.js 22.18.0 or newer on your computer.
- Hooks and the status line exist only in Claude Code in a terminal.

### Shell

```bash
curl -sL https://raw.githubusercontent.com/jsagir/mindrian-os-plugin/main/install.sh | bash
```

Built for people who have never opened a terminal; the full guide is on [the install page](https://mindrian-os.com/docs/install).

### Keep it current

```
/plugin marketplace update
claude plugin update mos@mindrian-marketplace
```

In Claude Desktop, open the marketplace in the plugin list and check for updates. Restart afterwards so the new version loads.

---

## A first session

```
/mos:new-project         tell Larry what you are exploring
/mos:beautiful-question  reframe the problem as a question
/mos:file-meeting        paste a transcript, Larry files it
/mos:graph               ask your room what contradicts what
```

Five minutes in, the room has more structure than a folder you spent an hour organizing. If you do not know which command to run, just talk. Larry routes you.

---

## The Brain

The Brain is Theo, the teaching graph behind Larry's methodology. It holds WHEN to use WHICH method and in WHAT sequence, drawn from 20 years of teaching. It installs with the plugin and registers silently on first use: no API key to paste, no account to create first. If you already hold a Brain key, it wins and nothing changes; the manual key is an override path, not a requirement.

**The Brain never sees your room.** Every query it answers carries a generic methodology question only, never your notes, your decisions or your meetings. When the graph has no answer, Larry says so instead of improvising.

Manual key and override path: [mindrian-os.com/brain-access](https://mindrian-os.com/brain-access)

---

## Pricing

The plugin is free. It requires a paid Claude plan, because it runs on top of Claude. The Brain installs with it, silently registered, at no separate cost.

---

## Works where Claude works

| Surface | What you get |
|---------|--------------|
| **Claude Code in a terminal** | Full power. Hooks fire, the status line shows, and you own the folder. Install `mos`. |
| **Claude Desktop: Cowork and Code tab** | Larry and the room tools on your computer. Install `mos-desktop`. |
| **Claude Desktop: Chat** | The skills and the commands. Larry talks; the room needs Cowork or the Code tab. |

---

## Links

- **Website**: [mindrian-os.com](https://mindrian-os.com)
- **Plugin repo and changelog**: [github.com/jsagir/mindrian-os-plugin](https://github.com/jsagir/mindrian-os-plugin)
- **Brain access**: [mindrian-os.com/brain-access](https://mindrian-os.com/brain-access)
- **Jonathan Sagir**: [LinkedIn](https://www.linkedin.com/in/jonathansagir/)

---

Install MindrianOS. Start thinking with Larry.

## License

Source-available (BSL 1.1), not open source. Copyright Jonathan Sagir and PWS / Mindrian.
