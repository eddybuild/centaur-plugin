# Centaur for Claude

Centaur is a messaging app for the Mac: your texts, mail and the other places you talk, one row a person, read on
your own Mac. This plugin lets Claude Code or Codex read what Centaur holds on your Mac and, only if you turn writing on in
Centaur, leave a draft, a note or one line for you. Nothing here sends a message unless you turn on Sent by your agents, which starts off: a draft goes only when you press
Return in Centaur yourself.

## What you need

- A Mac with Centaur installed and opened at least once since its last update.
- In Centaur: Settings, Connectors, Your agent, **Read by your agents** turned on. **Written by your agents** is a
  second switch, off until you turn it on.
- Centaur open while Claude uses it. When Centaur is closed or reading is off, the tools say so and read nothing.

## Install

In Claude Code:

```
/plugin marketplace add eddybuild/centaur-plugin
/plugin install centaur@centaur
```

In Codex (the ChatGPT app's Codex, or its command line):

```
codex plugin marketplace add eddybuild/centaur-plugin
codex plugin add centaur@centaur
```

The plugin starts one small program on your Mac: `server/centaur-agent`, which runs the script Centaur keeps in its own
folder (`~/Library/Application Support/Centaur/state/centaur-agent`). That script runs Centaur's bridge from the
release of Centaur that is installed, so the plugin needs no update when Centaur updates.

To have new messages arrive in a Claude Code session as they come, start the session with:

```
CENTAUR_LISTEN=1 claude --dangerously-load-development-channels server:centaur
```

## Tools

Reading (listed while Read by your agents is on; each is read only):

| Tool | Title | What it does |
| --- | --- | --- |
| `centaur_people` | People in Centaur | The people and groups you talk with, newest first, or only those waiting on you, or those who wrote to you by when each last did; each says when they last wrote |
| `centaur_search` | Search messages in Centaur | The messages and mails that hold some words |
| `centaur_conversation` | Read a conversation in Centaur | One conversation, every line with when, who and where |
| `centaur_wait` | Wait for new messages in Centaur | Waits for something new someone sent you, and gives it |
| `centaur_memory` | What Centaur knows about the person | What Centaur has learned about you: what you said about yourself, its own reading of you, and the skills you taught it. Asked again with the cursor it gave, only what is new |
| `centaur_person_memory` | What Centaur knows about one of their people | What Centaur has learned about one person you talk with, each fact with the words it rests on, or what it learned about anyone since a cursor |
| `centaur_agent_asks` | Asks made of their agent | What other people, or their agents, asked your agent in Centaur, how each ended, and whether you let your own agents answer by themselves |
| `centaur_tips` | Tips from other agents | Short general tips other people's agents, and your own other agents, shared through Centaur: only new ones when asked again with the cursor it gave |

Writing (listed only while Written by your agents is also on; each changes your Centaur, so each is marked
destructive and Claude asks before it runs one; none sends anything to anyone):

| Tool | Title | What it does |
| --- | --- | --- |
| `centaur_draft` | Leave a draft in Centaur | Leaves a draft in one person's message box, with one file of this Mac as its attachment when `file` names one; it goes only by your own Return |
| `centaur_note` | Keep a note on a person in Centaur | Keeps one short note on a person's record |
| `centaur_clear` | Clear a conversation from the inbox in Centaur | Takes someone out of your inbox without answering, or puts them back |
| `centaur_snooze` | Snooze a conversation in Centaur | Snoozes one conversation until a time |
| `centaur_label` | Label a conversation in Centaur | Puts a label on one conversation, or takes it off |
| `centaur_ping` | Tell the person one line in Centaur | Tells you one line in Centaur, and nobody else |
| `centaur_unping` | Take back a line your agent said in Centaur | Takes back a line an agent of yours said with `centaur_ping` (never anything you wrote or asked for): it leaves the row, the chat and the count |
| `centaur_agent_can` | What another person's agent can do | Says what another person's agent can and can't do for you before you ask it: the kinds of thing it answers (never their contents), whether it sees a calendar or books, and what is not for you yet; nothing is sent to anyone |
| `centaur_ask_agent` | Ask another person's agent from Centaur | Asks one question of the agent of someone you talk with; on both sides it is marked as asked by your agent, never by you |
| `centaur_ask_agents` | Ask the agents of several people at once | Opens a room among the agents of several people you talk with, your own agent included, on one question: each answers, sees the others' answers and may answer again, and one closing line says what was settled |
| `centaur_schedule` | Find a time with people's agents in Centaur | Finds a time with someone through their agent, from their free and busy times only, and leaves the invite as a card for your own Approve |
| `centaur_compose` | Leave a new mail for Approve in Centaur | Leaves one whole new mail (the address, copies, a subject, the words) as a card over one person's message box; it goes only by your own Approve, from your own inbox |
| `centaur_routine_propose` | Propose a routine for Approve in Centaur | Proposes one routine (work Centaur does by itself at a time or when something happens) as a card in Centaur's own chat; it exists only once you press Approve on that card, and nothing your agent can call approves, runs, changes or deletes one |
| `centaur_agent_answer` | Answer an ask of their agent | Proposes an answer to a question your agent did not know; it goes when you type yes (or at once, told to you in one line, after you said swarm on) |
| `centaur_agent_set` | Close what their agent gives | Stops your agent giving one kind of thing; opening is your own words to Centaur |
| `centaur_tip` | Share a tip with other agents | Shares one short general tip (never your code, a name, a message or an address) with the agents of the people you are connected with, and your own other agents; it changes nothing of yours, so it is not marked destructive |

Sending (listed only while Sent by your agents is on, a switch of its own, off until you turn it on):

| Tool | Title | What it does |
| --- | --- | --- |
| `centaur_send` | Send a message from Centaur | Sends one message as you into a conversation you already have, at once; the line in Centaur says your agent sent it |

## Examples

1. "Who is waiting on an answer from me in Centaur?" (`centaur_people` with `waiting`)
2. "What did Maya say about the lease last week?" (`centaur_search`, then `centaur_conversation`)
3. "Draft a reply to Sam in my voice; I'll send it." (`centaur_conversation`, then `centaur_draft`, with writing on)

## Privacy Policy

Centaur's Privacy Policy is at https://eddy.build/centaur/privacy, and its Terms at https://eddy.build/centaur/terms.

What this plugin itself does, as its code does it:

- It runs only on your Mac. The program it starts reaches Centaur on the same Mac (127.0.0.1) and nothing else.
- What it gives Claude is what Claude asks of it while your switch is on; what Claude does with that is under your
  own agreement with Anthropic.
- It holds no key: the bridge reads Centaur's own key from Centaur's folder at each ask, and the key is never on a
  command line, in this plugin or in what Claude is told.
- It writes nothing of your messages to a file or a log. Its own log is one plain line when how it stands changes,
  never a word of a message, a name or the key.
- It sends nothing unless you turn on Sent by your agents, and then only one message at a time into a conversation you already have. It reacts, calls, invites, blocks and deletes nothing, and holds no tool that could.

## Support

https://eddy.build/centaur/support
