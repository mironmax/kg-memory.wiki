# Memory in the desktop apps

The memory your agent builds in the terminal comes with you into Claude Desktop and the ChatGPT desktop app. Both connect to the same server on your machine, so a lesson learned in a Claude Code session is there when you open a Desktop chat, and what you settle in the ChatGPT app is there the next time Codex starts. Nothing is copied or synced: there is one memory, and every app reads and writes it.

What changes from app to app is how much happens on its own. In the terminal the memory arrives without being asked: at session start, with your prompts, with every file the agent opens. Some desktop surfaces work the same way. Others give the agent the memory tools but no automatic delivery, so the memory is used when the agent decides to read it. This page shows where you are on that scale and what to do in each place.

## Where the memory works on its own

| Where you work | Arrives on its own | Knows your project | What to do |
|---|---|---|---|
| **Claude Desktop, Code tab** | Yes | From the session folder | Nothing; it works as in the terminal |
| **ChatGPT app, Work** | Yes | From the project you choose | Choose the project |
| **Claude Desktop, Cowork** | No | From the folder you attach | Attach the folder; mention the knowledge graph |
| **Claude Desktop, Chat** | No | Only when you name it | Name the project, once per Desktop Project |
| **ChatGPT app, Chat** | — | — | Not available: use Work |

"Arrives on its own" means the app runs the plugin's hooks: the most important memories are in context before your first message, matching ones arrive with your prompts and with the files the agent opens, and the agent is nudged to write down what it had to work out twice. Without hooks, the agent still has the full set of memory tools; it just has to reach for them.

## Setting up

`kg setup` connects both apps when they are installed. The ChatGPT app shares its plugins with the Codex command-line tool; setup uses that tool when you have it, and otherwise the copy of Codex inside the app (checked on Linux; on macOS, install Codex CLI if `kg doctor` does not list Codex). `kg doctor` lists both. Two steps stay with you:

- **Claude Desktop**: fully quit it (not just close the window) and reopen it, so it loads the memory. If you ever connect it by hand, use its config file, not the "Add custom connector" dialog: custom connectors are contacted from Anthropic's servers and can't reach a server on your machine.
- **ChatGPT app**: the first time you start a Work session, the app asks you to review the plugin's hooks. Allow them. It can ask again after a plugin update; allow them again, or the memory loses everything that arrives on its own.

Both apps are supported on macOS and Linux. Windows is not supported yet.

## Claude Desktop

**Code tab.** This is Claude Code inside Desktop, hooks included. Open a session in your project folder and work as you would in the terminal. The agent says *"I have recalled KG Memories"* once it has read its memory.

**Cowork.** Open **Project or folder → Add folder** and choose your project; Desktop switches to Cowork with the folder attached. The agent now knows which project's memory to open, but nothing loads until it reads. A question about earlier work ("what did we decide about releases?") usually leads it there; starting with "check your knowledge graph" makes sure.

**Chat.** A chat has no folder, so the memory can't tell which project you mean, and without one it opens only your own memory: your preferences and the lessons that apply everywhere. Give it the project once and it stays:

1. Create a Desktop Project (**New project**).
2. Put this in the Project's instructions, with your own path:

   ```
   This project's local memory is the knowledge graph (kg tools).
   At the start of every chat, call kg_read with cwd=/path/to/your/project before answering.
   ```

3. Every chat you start in that Project begins by reading that project's memory.

For a one-off chat, name the path in your first message instead: *"My project is /path/to/your/project. What's next on the roadmap?"*

Say "knowledge graph" rather than just "memory". Asked what it remembers, a chat may look at claude.ai's own memory and profile settings and never open the knowledge graph.

## ChatGPT app

**Work.** Work is Codex inside the app, and it uses the same plugin, hooks and settings as Codex in the terminal. Choose your project (the first time: **New project**, then pick the folder) and the memory works as it does in Codex CLI. Without a project, the app runs the session in a scratch folder it creates, and the memory treats that as no project: you get your own memory, not a project's.

**Chat.** ChatGPT's Chat runs without access to your machine; the app says as much ("Local projects don't support Chat"). You can mention the plugin there, but its tools never reach the conversation. Switch to Work for anything that needs the memory.

## Keeping what you learn

Where the memory works on its own, the agent is prompted to write lessons down as it goes. In Cowork and Chat it isn't, so close a working session with one sentence: *"Save what we learned today to the knowledge graph."* It's worth saying in the other places too after a long session. Whatever is written is there for every app and every session from then on.

## What it can't do

- **Web and mobile.** claude.ai and chatgpt.com in a browser or on a phone reach only servers on the internet; the memory lives on your machine.
- **Read for you in Cowork and Chat.** Without hooks, the agent sees what it chooses to read. The tips above make that choice easy, not automatic.
- **Stay private from the model.** What the agent reads goes to the model provider like any other context. The memory server itself sends nothing anywhere.

## When something is off

- **No knowledge-graph tools in Claude Desktop**: run `kg doctor`. If Claude Desktop isn't ✓, run `kg setup --yes --only claude-desktop`, then fully quit and reopen Desktop.
- **A ChatGPT Work session starts without memory**: the hooks aren't allowed. Allow them in the app's hook review, then start a new session.
- **Tools are there but every call fails**: the memory server didn't start. `kg doctor` says why.
- **Answers come from the wrong project, or only from your own memory**: the agent wasn't told the project. In Claude Desktop, name the path or use the Desktop Project instruction above; in the ChatGPT app, choose the project in Work.
