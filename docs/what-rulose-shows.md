# What Rulose shows you

A plain-language guide to every number in Rulose's menu and widget: what it means, what's normal,
and what to do when it isn't. You don't need to know anything about computers to read it.

> For the website: each `##` section can be its own page or card. Numbers in **bold** are
> Rulose's default alert levels; you can change most of them in Settings → Alerts.

---

## Colours

Everywhere in Rulose, colour means the same thing:

| Colour | Meaning |
|---|---|
| Green (or the theme's normal colour) | Fine. Nothing to do. |
| **Orange** | Worth a look. Something is busy or getting full, but your Mac is coping. |
| **Red** | A real problem. Your Mac is likely slow, or about to run out of something. |

The menu bar icon turns orange or red too, so you can tell at a glance without opening the menu.

---

## Dev servers

The top of the menu lists **local servers**: programs on your Mac that are waiting for connections,
usually the website or app you're building. Rulose finds them on its own; you don't set anything up.

### Port (`:3000`, `:5173`, `:8080`…)

A port is like a door number on your Mac. A server "listens" on one, and your browser reaches it at
`http://localhost:3000`. Only one program can use a port at a time, which is why "port 3000 is
already in use" errors happen: something else (often a server you forgot about) is still on it.

Click a row to open it in your browser.

### The name and folder

Rulose shows the project the server belongs to, from the folder it was started in, so you see
"my-shop" instead of just "node". Hover over a row to see the runtime (Node, Python, Ruby, Go…),
what started it (VS Code, Terminal, Claude Code, Codex, Docker…) and the full folder.

### Stop

Stops the server properly: the server and everything it started (a dev server often runs several
helper processes). It asks politely first, and only forces it if the server doesn't stop.

### Pin, Recently stopped and Start again

- **Pin** keeps a server in the list even when it isn't running, so your usual projects are always
  one click away.
- **Recently stopped** lists servers that ran lately.
- **Start again** reopens the server the way it was started: the same command in the same folder,
  in Terminal (or `docker start` for a container).

### Docker containers

Containers that publish a port show up too, with their container name.

### Orange or red server rows

| What you see | What it means |
|---|---|
| High CPU | The server is working hard. **Orange from 80%, red from 150%** of one core (see "CPU" below for why it can pass 100%). A build or a big page load is normal; staying red for minutes usually means a loop or a stuck process. |
| High memory | The server is using a lot of memory. **Orange from 1 GB, red from 3 GB.** It's often a "memory leak": the server keeps taking memory and never gives it back. Restarting it helps. |
| Not answering | Rulose asked the server for a page and got no answer **3 times in a row**. It may be frozen or still starting. |

Only red problems send a notification, and only once until they clear, so a busy build never nags you.

### Show hidden

Your Mac runs many background programs that also listen on ports (AirPlay, Spotify, system
services). Rulose hides them so the list stays about your work. Tick **Show hidden** to see them.

---

## Memory

### 13.2 / 16 GB

**Memory** (also called RAM) is your Mac's short-term workspace. Every open app and browser tab
keeps what it's working on here, because it's thousands of times faster than the disk.

- The first number is how much is in use; the second is how much your Mac has.
- It's the same number as **Memory Used** in Activity Monitor.
- A Mac with lots of memory in use is **normal**: macOS uses free memory to keep things fast, and
  hands it back when an app needs it. A high number alone is not a problem. **Memory pressure** is
  what tells you whether it's a problem.

### Memory pressure

How hard macOS is working to fit everything into memory. It's the most honest "is my Mac short of
memory?" signal.

| Pressure | Meaning |
|---|---|
| normal | There's room. Nothing to do. |
| **high** (orange) | Memory is tight. macOS is squeezing (compressing) memory and moving some of it to disk. You may not notice yet. |
| **critical** (red) | Memory has run out. Apps get slow, the cursor may spin. Close the biggest apps (see below). |

### Swap

When memory runs out, macOS moves memory that hasn't been used recently onto the disk. That's
**swap**. The disk is far slower than memory, so a Mac that is swapping a lot feels slow.

- A big swap number on its own isn't a worry: macOS keeps it until you restart.
- What matters is swap **growing right now** while memory pressure is high. Rulose warns when swap
  grows by **1 GB within 10 minutes** under pressure.
- Swap is also why the apps below can add up to more than your Mac's memory: their totals include
  the parts that were moved to disk.

### Apps using the most memory

Open the Memory card to see which apps use the most, with all their helper processes added up.
"Google Chrome 58" means Chrome and its 58 helpers (each tab and extension is its own process).

- **Virtual machines (Docker, etc.)**: memory set aside for Docker or another virtual machine. It's
  often a big, fixed amount, reserved even when the containers are idle.
- **Other apps & macOS**: everything else, including macOS itself.
- **Free**: memory nothing is using right now.

**What to do when memory is tight:** quit or restart the biggest app at the top of the list. A browser
with many tabs is the usual cause.

---

## Battery

| What you see | Meaning |
|---|---|
| **93%** | Charge left. Orange at **15%** and red at **5%** when you're not plugged in. |
| Time left | How long macOS expects the battery to last at the current use. |
| Health | The battery's "Maximum Capacity" from System Settings: how much it can hold compared with when it was new. Batteries wear with use; around 80% is when Apple suggests a replacement. |
| Cycles | How many full charges the battery has been through (two half charges are one cycle). |

---

## Disk free

How much space is left on your Mac's drive. It's the same number Finder shows, and it includes
space macOS can free up by itself (old caches, iCloud files that are also in the cloud).

- **Orange below 20 GB or 10%, red below 5 GB.**
- A nearly full disk makes a Mac slow: macOS needs free space for swap and for updates.
- To free space: empty the Trash, delete old downloads and installers, or look at
  System Settings → General → Storage.

---

## CPU

### 24%

The **CPU** (processor) is the part of your Mac that does the work. The percentage is how busy it is,
**all cores together**: 100% means every core is fully busy.

- Low numbers are normal most of the time. Short bursts to 100% (opening an app, a build, an export)
  are normal too.
- **Orange when it stays above 85% for a full minute.**

### 8 cores and the bars per core

A core is one worker inside the processor. Modern Macs have 8, 10 or more, so they can do several
things at once. Open the CPU card to see one bar per core.

- The bar's colours show who is using the core: **green** for your apps, **red** for macOS itself
  (the "kernel": moving files, drivers, memory management). Lots of red usually means macOS is busy
  with the disk or with swap.
- Some cores are **efficiency** cores (slower, for light background work) and some are
  **performance** cores. It's normal for them to look uneven.

### Why a program can show more than 100%

For a single program (a server, or a process in the list), **100% means one full core**. A program
that uses four cores at once shows 400%. That's why server alerts start at 80% and go red at 150%.

### Load average (`load 2.1`)

How many tasks are **running or waiting for their turn** on the CPU, averaged over the last few
minutes. Think of it as the queue at a shop:

- Load below your number of cores: no queue. Everything gets served at once.
- Load about the same as your cores: busy but fine.
- **Load well above your cores** (Rulose warns at **1.5 × the cores**, averaged over 5 minutes):
  tasks are waiting. Things feel sluggish even if the CPU percentage doesn't look extreme.

### Busiest processes

The programs using the most CPU right now, with their memory. A **process** is one running program;
apps are often several processes (an app and its helpers). Names like "Renderer" or "Helper" belong
to the app in front of them.

---

## Heat

When a Mac gets hot, macOS slows the processor down on purpose to cool it (**thermal throttling**).
Your Mac then feels slow even though the CPU number looks normal.

- **Orange** when macOS starts slowing the chip, **red** when it's slowing it a lot.
- Common causes: heavy work for a long time, blocked air vents, a soft surface like a bed or sofa,
  a hot room or direct sun.

---

## Slowdown tips

When your Mac is struggling, Rulose puts a card at the top of the menu that says **what's wrong**
in plain words and **names the biggest cause** ("Google Chrome is using 18.2 GB"), with a button to
quit it.

It looks at the things that actually make a Mac feel slow: CPU busy for a long time, high load,
memory pressure, swap growing, and heat. Low battery or a full disk show in their own rows instead.
With sounds on, you hear one sound when things get worse and another when your Mac recovers.

---

## AI usage (Claude and Codex)

If you use Claude (Claude Code or the Claude app) or Codex (ChatGPT), your plan has **usage limits**:
how much you can use it before you have to wait. Rulose shows how much of each limit you've used, so
you're not surprised by "limit reached" in the middle of your work.

| What you see | Meaning |
|---|---|
| **5-hour limit** | A short window. Your usage in it resets a few hours after you start; "resets 2:59 PM" says when. |
| **Weekly** | A longer limit that resets once a week. Claude can show separate weekly limits for its Opus and Sonnet models. |
| **42%** | How much of that limit you've used. 100% means you're out until it resets. |
| Plan (`Pro`, `Max`, `Plus`) | Which plan you're on. |

- Orange from **80%**, red from **95%**, with a notification and a sound at each (you can turn that
  off in Settings → General → AI usage).
- Rulose asks Claude Code or Codex on your Mac for these numbers, the same way their own `/usage` and
  `/status` commands do. It never sees your password or login, and it doesn't use up any of your limit.

---

## The desktop widget

A small window on your desktop with the numbers you choose (CPU, memory, swap, load, disk, battery,
dev servers, Claude, Codex), two to a row. They mean exactly what they mean in the menu. Click it to
open the full view; pin it to keep it above other windows.

---

## Rulose itself

The footer shows **Rulose's own CPU and memory**, so you can see that the monitor isn't the thing
slowing your Mac down. It's usually well under 1% CPU.
