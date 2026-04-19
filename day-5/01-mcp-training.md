# SESSION 1: MCP — Model Context Protocol (2:00 PM – 3:00 PM)

## Connecting AI to Your Real World

---

## 🧠 What is MCP? (10 min — 2:00 – 2:10 PM)

### Explain to Audience

> **MCP (Model Context Protocol)** is a universal standard that lets AI assistants like Claude connect to external tools and services — just like how USB lets you plug any device into any computer.

### Simple Analogy for the Audience

```
Without MCP:  AI lives in a chat box. It can only read and write text.
With MCP:     AI can control your desktop, read your calendar, play music, 
              open files, search the web — it becomes your digital assistant.
```

### Key Concepts (Whiteboard / Slide)

```
┌─────────────┐       MCP Protocol       ┌─────────────────┐
│  MCP CLIENT  │ ◄──────────────────────► │   MCP SERVER    │
│ (Claude Code)│                          │ (Desktop, Spotify│
│              │   "Play some music"      │  Calendar, etc.) │
└─────────────┘                          └─────────────────┘
     YOU                                    YOUR TOOLS
```

**Three Parts:**
1. **MCP Client** — The AI app (Claude Code) that sends requests
2. **MCP Server** — The bridge that connects AI to a specific tool
3. **MCP Protocol** — The common language they speak

### Why Should OPG Power Care?

- Imagine asking AI: *"Schedule a maintenance review meeting for all plant managers next Tuesday at 10 AM"* — and it actually creates the calendar event
- Or: *"Open the Q3 generation report from my desktop"* — and it does
- This is MCP in action

---

## 🛠️ Setup: Claude Code as MCP Client (15 min — 2:10 – 2:25 PM)

### Step 1: Install Claude Code

> **Pre-requisite:** Node.js must be installed. If not:

```bash
# macOS
brew install node

# Windows - download from https://nodejs.org/
# Choose LTS version
```

**Install Claude Code:**

```bash
npm install -g @anthropic-ai/claude-code
```

**Launch Claude Code:**

```bash
claude
```

### Step 2: First-Time Setup

When Claude Code launches for the first time:
1. It will ask you to authenticate — use your **free Anthropic account**
2. Select **Claude Sonnet 4.6** as the model (available on free tier)
3. You'll see a terminal-like interface — this IS your MCP client

### Step 3: Verify It's Working

Type in Claude Code:
```
What model are you using? What tools do you have access to?
```

You should see it respond with its capabilities.

---

## 🖥️ Demo 1: Desktop MCP Server (10 min — 2:25 – 2:35 PM)

### What It Does
Lets Claude Code interact with your computer — open apps, read files, take screenshots, control windows.

### Setup

Add the Desktop MCP server to Claude Code's config:

```bash
claude mcp add desktop-server npx -y @anthropic-ai/mcp-desktop
```

Or manually edit the config file:

**macOS:** `~/.claude/claude_desktop_config.json`
**Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "desktop": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-desktop"]
    }
  }
}
```

Restart Claude Code after adding the config.

### Live Demo — Try These Prompts

**Prompt 1: Screenshot**
```
Take a screenshot of my current screen and describe what you see.
```

**Prompt 2: File Operations**
```
List all the PDF files on my Desktop.
```

**Prompt 3: Open an Application**
```
Open the Calculator app on my computer.
```

### 👥 Audience Exercise (2 minutes)
> Everyone: Install the desktop MCP server, restart Claude Code, and ask it to take a screenshot of your screen.

---

## 🎵 Demo 2: Spotify MCP Server (10 min — 2:35 – 2:45 PM)

### What It Does
Lets Claude Code control Spotify — play songs, pause, skip, search, create playlists.

### Setup

```bash
claude mcp add spotify npx -y mcp-spotify
```

Or in config:

```json
{
  "mcpServers": {
    "spotify": {
      "command": "npx",
      "args": ["-y", "mcp-spotify"]
    }
  }
}
```

> **Note:** On first use, it will open a browser window for Spotify OAuth. Log in with your Spotify account (free account works).

### Live Demo — Try These Prompts

**Prompt 1: Play Music**
```
Play some relaxing instrumental music on Spotify.
```

**Prompt 2: Search and Play**
```
Search for "A.R. Rahman" on Spotify and play his top track.
```

**Prompt 3: Control Playback**
```
Pause the music. Now skip to the next track. Resume playing.
```

**Prompt 4: Fun Demo**
```
Create a playlist called "OPG Power Vibes" with 5 upbeat Indian songs.
```

### 👥 Audience Exercise (2 minutes)
> Everyone: Connect Spotify and ask Claude to play your favorite song.

---

## 📅 Demo 3: Google Calendar MCP Server (10 min — 2:45 – 2:55 PM)

### What It Does
Lets Claude Code read, create, and manage Google Calendar events.

### Setup

```bash
claude mcp add google-calendar npx -y @anthropic-ai/mcp-google-calendar
```

Or in config:

```json
{
  "mcpServers": {
    "google-calendar": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-google-calendar"]
    }
  }
}
```

> **Note:** First use requires Google OAuth. A browser window will open — sign in with your Google account and grant calendar permissions.

### Live Demo — Try These Prompts

**Prompt 1: Check Schedule**
```
What meetings do I have scheduled for this week?
```

**Prompt 2: Create an Event**
```
Schedule a meeting called "AI Training Follow-up" for next Monday at 10 AM IST, 
duration 1 hour. Add a note: "Review Day 5 learnings and discuss automation ideas."
```

**Prompt 3: Smart Scheduling**
```
Find a free 30-minute slot tomorrow afternoon and schedule a "Team Sync" meeting.
```

**Prompt 4: OPG-Relevant Demo**
```
Create a recurring weekly event called "Plant Performance Review" every Monday 
at 9 AM for the next 4 weeks. Description: "Review weekly generation metrics 
and maintenance schedules."
```

### 👥 Audience Exercise (2 minutes)
> Everyone: Connect Google Calendar and ask Claude to show your upcoming events.

---

## 🔗 Combining MCP Servers — The Power Move (5 min — 2:55 – 3:00 PM)

### The Full Config

When you have all three servers configured:

```json
{
  "mcpServers": {
    "desktop": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-desktop"]
    },
    "spotify": {
      "command": "npx",
      "args": ["-y", "mcp-spotify"]
    },
    "google-calendar": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-google-calendar"]
    }
  }
}
```

### Multi-Tool Prompts (The Wow Factor)

**Prompt 1:**
```
Check my calendar for today. If I have no meetings in the next hour, 
play some focus music on Spotify and open my Documents folder.
```

**Prompt 2:**
```
Take a screenshot of my screen, then check what meetings I have tomorrow, 
and play some motivational music while I review my schedule.
```

### Key Takeaway for the Audience

> **MCP transforms AI from a chatbot into a digital employee.** It can interact with your actual tools — just like a human assistant would. And we just set it up in under an hour, for free.

---

## 🔍 Quick Reference: Useful MCP Servers

| MCP Server | What It Does | Install Command |
|-----------|-------------|-----------------|
| Desktop | Control computer, files, screenshots | `npx @anthropic-ai/mcp-desktop` |
| Spotify | Music playback control | `npx mcp-spotify` |
| Google Calendar | Calendar management | `npx @anthropic-ai/mcp-google-calendar` |
| Brave Search | Web search | `npx @anthropic-ai/mcp-brave-search` |
| File System | Read/write files | `npx @anthropic-ai/mcp-filesystem` |
| GitHub | Repo management | `npx @anthropic-ai/mcp-github` |
| Slack | Messaging | `npx @anthropic-ai/mcp-slack` |
| Google Drive | Drive file access | `npx @anthropic-ai/mcp-google-drive` |

> **Explore more:** https://github.com/modelcontextprotocol/servers

---

## 🧊 Troubleshooting

| Problem | Solution |
|---------|----------|
| "Command not found: claude" | Run `npm install -g @anthropic-ai/claude-code` again |
| MCP server won't connect | Restart Claude Code after adding config |
| Spotify OAuth fails | Make sure you have a Spotify account (free works) |
| Google Calendar permission denied | Re-run and allow all calendar permissions |
| "Model not available" | Ensure you've selected Sonnet 4.6 in settings |
| Config file not found | Create the file manually at the paths shown above |
