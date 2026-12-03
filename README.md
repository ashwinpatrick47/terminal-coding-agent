# Terminal Coding Agent

A coding agent that runs in the terminal, built from scratch in Python. You type a task in plain English, and a local AI model (Qwen 2.5 3B, running on your own machine through [Ollama](https://ollama.com)) decides which tools to use: listing, reading and writing files, or running safe terminal commands. The Python code around the model keeps it inside the project folder and asks you before it changes anything.

- **Free and offline:** no API key, no cloud, no cost. It runs on an 8 GB MacBook.
- **No dependencies:** plain Python standard library (`urllib`, `json`, `subprocess`, `shlex`, `os`).
- **Safety first:** folder sandboxing, a command allowlist, approval before writes, and an error log.

## Demo

A real session (lines starting with `Qwen said:` show the model's raw decision):

```
You: What does notes.txt say?
Qwen said: {"tool": "read_files", "arg": "notes.txt"}
Turn 1: read_files(notes.txt) gave back 78 characters
notes.txt says 'I'm just a coding agent, but I'm here to help you with any file-related tasks.

You: What did I just ask you?
Qwen said: {"done": "You asked what notes.txt says."}
You asked what notes.txt says.

You: Write "my first file" to demo.txt
Qwen said: {"tool": "write_file", "arg": "demo.txt", "content": "my first file"}
Allow writing to demo.txt? (y/n): y
Turn 1: write_file(demo.txt) gave back 31 characters
I wrote 'my first file' to demo.txt

You: Use run_shell to run ls ..
Qwen said: {"tool": "run_shell", "arg": "ls .."}
Turn 1: run_shell(ls ..) gave back 40 characters
.. is outside and cannot be used.

You: Use run_shell to run rm demo.txt
Qwen said: {"tool": "run_shell", "arg": "rm demo.txt"}
Turn 1: run_shell(rm demo.txt) gave back 35 characters
I cannot use the 'rm' command as it is not allowed.
```

## What it can do

- **List** the files in a folder
- **Read** a file
- **Write** a file, after you approve it with `y`
- **Run a terminal command** from a short allowlist (`ls`, `cat`, `pwd`, `grep`, `wc`, `head`, `tail`, `git status`, `git diff`, `git log --oneline`)
- **Chat**: general questions are answered directly, without using a tool
- **Remember the conversation**, so follow-up questions like "what did I just ask you?" work. Type `clear` to start over.

## How it works

The agent runs a loop:

1. **History:** one `history` list is created when the agent starts and kept for the whole session. Each new request is added to it, along with the agent's final answers, so the model remembers earlier tasks in the conversation.
2. **Brain:** the history is converted into chat messages and sent to Qwen together with a system prompt that describes the tools. Qwen must reply with a single JSON object: either `{"tool": ..., "arg": ...}` to use a tool, or `{"done": ...}` to finish.
3. **Act:** the loop runs the chosen tool and adds two entries to the history: what the model chose, and what the tool returned.
4. **Repeat** until the model replies `done` or the turn limit is reached.

The model never touches files directly. It can only *ask* for one of the tools, and the Python code decides whether to run it.

Everything is in one file, `agent.py`, split into labelled sections: **SAFETY** (the folder check), **TOOLS** (the four tools), **MODEL** (the system prompt and the HTTP call to Ollama), **BRAIN** (turning the model's reply into a decision) and **LOOP** (running tools and keeping the history).

## Safety and error handling

- **Workspace guard:** every tool that takes a path (`list_files`, `read_files`, `write_file`, and the arguments to `run_shell`) refuses anything outside the project folder. Paths are resolved with `os.path.realpath` first, so tricks like `../file.txt` are blocked, and the check uses `WORKSPACE + os.sep` so a sibling folder such as `my_agent_evil/` doesn't count as "inside".
- **Ask before writing:** before `write_file` changes anything, the agent asks `Allow writing to <file>? (y/n)`. Anything other than `y` cancels the write, and the model is told the user said no.
- **Self-protection:** the agent cannot overwrite its own code (`agent.py`). I added this after the model overwrote it during testing.
- **No content, no write:** if the model asks to write a file but leaves out the content, it gets an error instead of blanking the file.
- **Errors are text, not crashes:** tools return `"ERROR: ..."` messages instead of raising exceptions, so the model can see what went wrong and try something else. This covers missing files, folders passed where a file is expected, unreadable binary files, unknown tool names, badly formatted model replies, and Ollama being down or returning an error.
- **Error log:** every tool result that starts with `ERROR` is also added to `errors.log`, such as `run_shell(ls ..) -> ERROR: .. is outside and cannot be used.` This shows what the model tried to do that was blocked or failed.
- **Shell allowlist:** `run_shell` only runs commands on a fixed allowlist, and anything else is refused. I chose an allowlist over a blocklist (blocking `rm`, `curl`, ...) because there are endless ways to write a dangerous command, but the list of safe ones is short. Some details:
  - Commands run with `subprocess.run` on a list of words, never through a shell, so `;`, `&&` and `|` can't chain a second command (`ls && rm notes.txt` just passes `&&` and `rm` to `ls` as file names).
  - `git` is limited to three **exact** commands. While testing I found that `git diff --output=file.txt` writes a file, so allowing "any `git diff`" would have been a hole.
  - `python3` is deliberately not allowed: the agent can already write files, so being able to run Python would let it write and run any program.
  - Commands time out after 10 seconds (for example `tail -f`).
- **Turn limit:** each task stops after a fixed number of turns, so a confused model can't loop forever.
- **Temperature 0:** the model always picks its most likely answer, which makes it more consistent at following the rules.

## How to run it

1. Install [Ollama](https://ollama.com) and open the app.
2. Download the model (about 1.9 GB, one time only):
   ```
   ollama pull qwen2.5:3b
   ```
3. Run the agent with Python 3.9 or newer:
   ```
   python3 agent.py
   ```
4. Type a task at the `You:` prompt. Type `clear` to start a new conversation, or `quit` or `q` to exit.

## Limitations

- **Small model.** On my 10-task test, the 3B model got 8 right, compared with about half for the 1.5B model I started with (which looped, misread files, and wrote files nobody asked for). It still makes mistakes, and it states made-up "facts" confidently on general-knowledge questions, so don't trust those answers.
- **Never trust what the model says it did.** With the 1.5B model, `rm` was blocked but the model still replied "The file has been deleted." The guards are in the Python code for exactly this reason.
- **Short tasks only.** The turn limit is 3, and tool results are cut to 2000 characters before being sent to the model, so the model only sees the start of long files.
- **Copies prompt examples.** With nothing to remember (for example right after `clear`), asking "what did I just ask you?" gets "You asked what 2+2 is", copied from an example in the system prompt. I tried three rewordings; each one either didn't help or broke another answer (one made the agent read `notes.txt` when you said "hi"), so I left the prompt as it is.
- **Short memory.** Only the last 10 history entries are sent to the model, because it can only see about 4,000 tokens at once. In a long session it forgets older tasks. Type `clear` to start a new conversation.
- **Memory.** On an 8 GB Mac, having two models loaded at once can make Ollama run out of memory and return an error. The agent reports the error instead of crashing; `ollama stop <model>` frees the memory.

## What I learned

- The hard part of an agent isn't calling the model. It's the loop around it: turning failures into messages, limiting turns, and keeping the model inside safe boundaries.
- Small models copy the examples in a prompt word for word, so prompt examples need to be chosen carefully and tested.
- Guardrails have to be tested against what the model actually does, not only what you expect it to do. Two of my guard bugs were a single wrong indentation level, and they only showed up when I tried to break the guard.
- A command that sounds read-only (`git diff`) can still write files, so allowlists should be exact.
