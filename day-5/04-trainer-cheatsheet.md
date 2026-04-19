# 📋 Trainer Cheat Sheet — Day 5

## Pre-Session Checklist (Before 2 PM)

- [ ] Laptop charged & internet working
- [ ] Node.js installed (`node --version`)
- [ ] Claude Code installed (`claude --version`)
- [ ] Claude Code free account authenticated
- [ ] Spotify account logged in (any tier)
- [ ] Google account ready (for Calendar + Colab)
- [ ] Groq API key ready (console.groq.com)
- [ ] Google Colab open in browser tab
- [ ] Google AI Studio open in browser tab
- [ ] This cheat sheet open on second screen / printed

## Audience Setup Requirements

Ask everyone to have ready:

- [ ] Laptop with Chrome browser
- [ ] Google account (for Colab)
- [ ] Node.js installed (for MCP section)
- [ ] Spotify account (free, for MCP demo)

---

## Session 1 Flow: MCP (2:00 – 3:00 PM)

| Time | What              | Trainer Action                          |
| ---- | ----------------- | --------------------------------------- |
| 2:00 | What is MCP       | Explain + draw diagram on whiteboard    |
| 2:10 | Claude Code setup | Live install, everyone follows along    |
| 2:25 | Desktop MCP       | Demo screenshot, file listing           |
| 2:35 | Spotify MCP       | Demo play/pause/search (crowd favorite) |
| 2:45 | Calendar MCP      | Demo create event, check schedule       |
| 2:55 | Multi-tool combo  | Show combined prompt (wow moment)       |

**If something breaks:** Have the JSON configs ready to paste. Most issues = restart Claude Code.

---

## Session 2 Flow: Colab + Automation (3:00 – 5:00 PM)

| Time | What                   | Trainer Action                             |
| ---- | ---------------------- | ------------------------------------------ |
| 3:00 | What is Colab          | Open Colab, explain the interface          |
| 3:10 | Setup (Groq key)       | Everyone installs libraries, sets API key  |
| 3:15 | Master prompt template | MOST IMPORTANT SLIDE — show the prompt    |
| 3:25 | RAG Bot demo           | Flagship demo, upload a PDF, ask questions |
| 3:40 | QR Code                | Quick win, everyone generates a QR code    |
| 3:45 | CV Analyzer            | HR stakeholders love this one              |
| 3:55 | Excel Analyzer         | Upload any CSV, ask questions              |
| 4:05 | Invoice Analyzer       | Finance hook                               |
| 4:15 | Generation Report      | Operations-specific, OPG relevant          |
| 4:25 | Coal Quality           | Plant-specific, very OPG relevant          |
| 4:35 | Contract Extractor     | Legal/compliance angle                     |
| 4:45 | Audience choice        | Let them pick 2 from the remaining list    |

**Backup plan if Groq is slow:** Have pre-run outputs saved as screenshots.

---

## Emergency Troubleshooting

| Problem                   | Fix                                           |
| ------------------------- | --------------------------------------------- |
| Groq rate limit           | Wait 60 seconds, or switch to backup key      |
| Colab disconnects         | Click "Reconnect" button at top               |
| `!pip install` fails    | Add `--user` flag or restart runtime        |
| Gradio link doesn't open  | Use the `share=True` public URL             |
| Claude Code won't install | Use `npx @anthropic-ai/claude-code` instead |
| MCP server timeout        | Restart Claude Code, check Node.js version    |

---

## Key URLs to Have Open

1. https://colab.research.google.com
2. https://console.groq.com
3. https://aistudio.google.com
4. https://github.com/modelcontextprotocol/servers
