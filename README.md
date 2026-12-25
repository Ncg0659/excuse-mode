# 🙃 excuse-mode

**Your coding agent makes up a ridiculous excuse for every task. Then does it perfectly anyway.**

![A terminal: the agent gives a silly excuse about a div and a span, then an accurate report](assets/demo.gif)

*Illustration of the format. The excuse is theater, the report is real.*

[Install](#install) · [Use](#use) · [Hall of Fame](#hall-of-fame-) · [Türkçe](#türkçe)

## Why?
Because shipping code at 2 a.m. deserves a little joy. And because it's a nice demo of a serious idea: personality can live on top of an agent *without ever bending the truth*.

## Features
- 🎭 **One-line excuse** before each finished task
- 🎚️ **Three levels** — `level 1` mild grumble, `level 2` dramatic (default), `level 3` epic prophecy
- 🌍 **Any language** — excuses come in your language (Türkçe çay bahaneleri dahil ☕)
- 🛑 **Auto-pauses** for security issues, data loss, production incidents or when you're stressed
- ✅ **Never lies** — errors, skipped steps and untested parts are always reported honestly

## Install

**Claude Code** (plugin, two commands in your terminal)
```bash
claude plugin marketplace add Ncg0659/excuse-mode
claude plugin install excuse-mode@excuse-mode
```

**Codex, Cursor and other agents that read `SKILL.md`**
```bash
npx skills add Ncg0659/excuse-mode
```

**claude.ai**: zip the `skills/excuse-mode` folder and upload it as a custom skill.

<details>
<summary>Manual install</summary>

```bash
git clone https://github.com/Ncg0659/excuse-mode.git
mkdir -p ~/.claude/skills
cp -r excuse-mode/skills/* ~/.claude/skills/
```
</details>

## Use
| Say | Effect |
|---|---|
| `excuse mode on` / `bahane modu aç` | Turn on |
| `level 3` | Maximum drama |
| `excuse mode off` / `bahane modu kapat` | Back to normal |

It never turns itself on.

## Hall of Fame 🏆
Got an excuse your agent generated that made you laugh? Open a PR adding it to [`EXCUSES.md`](EXCUSES.md).

## Türkçe
Ajanınız her işin sonunda önce tek satırlık saçma bir bahane uydurur, sonra işi eksiksiz ve dürüstçe raporlar. Kurduktan sonra `bahane modu aç` yazın, kapatmak için `bahane modu kapat`. Türkçe skill'ler için: [claude-skills-tr](https://github.com/Ncg0659/claude-skills-tr).

If it made you smile, a ⭐ helps other people find it.

## License
MIT
