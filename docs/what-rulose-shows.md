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
| Grey or white | Fine. Nothing to do. |
| Lavender | Your dev servers, network traffic and AI limits. Not a warning. |
| **Orange** | Worth a look. Something is busy or getting full, but your Mac is coping. |
| **Red** | A real problem. Your Mac is likely slow, or about to run out of something. |

The menu bar icon turns orange or red too, so you can tell at a glance without opening the menu.

---

## Grid or list

Home can show your Mac's numbers as a **grid** or a **list**. Switch with the two small icons at the top right.
Rulose remembers your choice, and the window and the big widget use it too.

---

## Lock screen

Leaving your Mac to finish something, or falling asleep while Claude works? Click the **lock** at the bottom of the menu,
or press **⌃⌥L** from any app. The screen goes black and dim to save battery and shows a clock with your Mac's numbers, your
running servers and your AI limits, updated once a minute. Your Mac stays awake, so everything keeps running. If you turned on agent alerts, it also shows when Claude or Codex finished.

- **To come back,** click or press any key. macOS then asks for your password or Touch ID (you can turn that off in Settings → General).
- **Brightness:** pick Lowest, Low, Half or Don't change in Settings → General. It goes back when you come back.
- **On battery,** your Mac may sleep again once the battery reaches your warning level (15% unless you changed it).
- **Closing the lid** still puts your Mac to sleep.
- **Start by itself:** in Settings → General, pick how long after your last touch. Choose a shorter time than the one in
  System Settings → Lock Screen for turning the display off, or macOS turns the screen off first and your Mac may sleep.

---

## Keyboard shortcuts

- **⌃⌥R** opens Rulose from any app.
- **⌃⌥L** starts the lock screen.

They're shown in the menu, next to the name and the lock. To change one, click the one next to the name or go to Settings → General, click it and press the new keys. The small x turns it off.

---

## Dev servers

The **Servers** tab, right under Home, lists your **local servers**: programs on your Mac that are waiting for connections,
usually the website or app you're building. Rulose finds them on its own; you don't set anything up.
The number on its icon is how many are running. It turns orange or red when one of them has a problem.

### Port (`:3000`, `:5173`, `:8080`…)

A port is like a door number on your Mac. A server "listens" on one, and your browser reaches it at
`http://localhost:3000`. Only one program can use a port at a time, which is why "port 3000 is
already in use" errors happen: something else (often a server you forgot about) is still on it.

Click a row to open it in your browser. The small icon says what it is: a terminal for apps, a cylinder for
databases, a box for Docker containers. It turns orange or red when the server has a problem.

### The name and folder

Rulose shows the project the server belongs to, from the folder it was started in, so you see
"my-shop" instead of just "node". Under it, a small line in the Servers tab shows the folder, the command
and what started it: `~/code/my-shop · pnpm dev · VS Code`. A long folder is cut to its
last two names. A stray says "terminal closed" there instead.
Values of options like `--password` or `--token` show as `•••`. Hover over a row for the full command and the runtime
(Node, Python, Ruby, Go…).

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

## Local Databases

Click the database icon on the left of the menu to see your local databases: Postgres, Redis, MySQL,
MongoDB and others, whether they run in Docker, were installed with Homebrew, or you started them yourself
(say, `redis-server` in Terminal). Stopped Docker and Homebrew ones are listed too, with a **Start** button;
running ones show their memory, a **Stop** button and **Copy**, which copies an address like
`postgres://localhost:5432` (never a password). Ones you started yourself say "Started by hand" and have
**Stop** but no Start: start them again the way you did. Rulose only looks while this panel is open.

Don't need it? The AI and Local Databases panels each have an on/off switch at the top (also in Settings). With **AI** off, Rulose stops
checking your Claude and Codex limits completely; with **Local Databases** off, it never asks Docker or Homebrew.

## Redis

Click the Redis icon (stacked layers) to watch any Redis: on this Mac, in the cloud (Upstash, AWS…) or
in production. Each one gets a card:

- **Memory:** a bar against its limit, orange from 80% and red from 95%. Near the limit, Redis starts
  dropping keys or refusing writes, which is usually why things slow down.
- **Clients, hit rate** (how many reads found their key, over the last few minutes), and two small graphs:
  commands per second and memory over the last 5 minutes.
- **Keys**, how many expire, and **evicted** (orange when it goes up: Redis is dropping keys to make room).
- **Rejected** connections (red when it goes up: Redis hit its client limit), uptime and version.
- **Slow:** commands Redis logged as slow in the last 10 minutes, name and time only.

The dot by the name is green, orange or red for the worst of these. If Rulose can't reach a Redis, the
card keeps its last numbers in grey and says why, in plain words: for example "Nothing is answering on
port 6379", "Wrong user or password", or, for AWS, that it probably only accepts connections from inside
its network (connect your VPN or an SSH tunnel).

**Adding one:** click **Add Redis…** and paste the `redis://` or `rediss://` link from your provider (a whole
`redis-cli --tls -u …` line works too); it fills everything in. **Test** tries it once, **Save** keeps it.
Redis on this Mac is listed under "On this Mac" with a **Connect** button. The password goes to your Mac's
Keychain, nowhere else. **Check every** sets how often Rulose asks (2, 10 or 30 seconds; each check is one
or two small commands), and only while this panel is open. Edit or remove a connection from its **…** menu.

## Tools

Click the `{ }` icon on the left of the menu for six small tools developers reach for every day, including
a password generator (pick the length and characters; it's made on your Mac and never saved). They work
right in the panel: pick one from the tabs at the top and start typing or pasting, the box is ready. Press Esc
to leave the box, and Esc again to close the panel. For long JSON, click ⤢ to open the tool in the bigger
**Rulose Tools** window, which also stays open while you copy from other apps.

Close the menu while a panel (Tools, Redis, Local Databases or AI) is open and open it again within 5 minutes: you're back on
that panel, with what you typed in Tools still there. After 5 minutes the menu starts on Home again.

| Tool | What it does |
|---|---|
| JSON Formatter | Makes JSON readable (or squeezes it onto one line), and says where it's broken if it isn't valid. |
| QR Code | Turns any text or link into a QR code you can copy or save as a picture. |
| Base64 | Encodes text to Base64 and back, with accents and emoji. |
| Regex Tester | Shows what a pattern matches as you type, with each group. |
| UUID Generator | Makes up to 100 UUIDs, ULIDs or NanoIDs at once. |

Everything runs on your Mac: nothing you paste goes online, and nothing is saved when Rulose quits.

### Orange or red server rows

| What you see | What it means |
|---|---|
| High CPU | The server is working hard. **Orange from 80%, red from 150%** of one core (see "CPU" below for why it can pass 100%). A build or a big page load is normal; staying red for minutes usually means a loop or a stuck process. |
| High memory | The server is using a lot of memory. **Orange from 1 GB, red from 3 GB.** It's often a "memory leak": the server keeps taking memory and never gives it back. Restarting it helps. |
| Not answering | Rulose asked the server for a page and got no answer **3 times in a row**. It may be frozen or still starting. |

Only red problems send a notification, and only once until they clear, so a busy build never nags you.

### Show hidden

Your Mac runs many background programs that also listen on ports (AirPlay, Spotify, system
services). Rulose hides them so the list stays about your work. Tick **Show hidden** at the end of the list to see them.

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

Open the Memory tab to see which apps use the most, with all their helper processes added up.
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
things at once. Open the CPU tab to see one bar per core, and the busiest programs under them.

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

## Temperature

The hottest spot of your Mac's chip, in °C or °F (it follows System Settings). 40 to 60 °C is normal for everyday work, and up to
about 100 °C is normal under heavy work: the chip protects itself. The row is hidden on Macs that don't share this number.

## GPU

How busy the graphics chip is, with a line for the last few minutes. High is normal for games, video and local AI models.

## Network

How fast your Mac is downloading right now, over Wi-Fi or cable, with a line for the last few minutes. Hover to see upload too.

## Heat

When a Mac gets hot, macOS slows the processor down on purpose to cool it (**thermal throttling**).
Your Mac then feels slow even though the CPU number looks normal.

- **Orange** when macOS starts slowing the chip, **red** when it's slowing it a lot.
- Common causes: heavy work for a long time, blocked air vents, a soft surface like a bed or sofa,
  a hot room or direct sun.

### Hot bag alert

Sometimes a Mac doesn't really sleep when you close the lid: Docker, a dev server or something stuck keeps
it busy in your bag, where it gets hot and drains the battery.

- If your Mac stays **awake for 3 minutes with the lid closed** on battery (and no external screen),
  Rulose puts it to sleep. Your apps and servers stay as they were.
- Plugged in, Rulose only steps in if the Mac gets hot, so backups and updates that run with the lid
  closed aren't interrupted.
- When you open the lid, a notification tells you how long it was awake, if it got hot, how much battery
  it used and which apps were busiest.
- If you keep your Mac awake on purpose with an app like Amphetamine, Rulose leaves it alone unless it
  gets hot or the battery is almost empty.
- Turn it off in Settings → Alerts → **Hot bag alert**.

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
- On the menu itself you see one short line (`AI limits  Claude 4%  Codex 24%`). Click it, or the sparkle icon on
  the left, to open the **AI panel** beside the menu with the full limits and **Burn**.

### Burn: tokens and what they'd cost

The AI panel also shows how many tokens Claude Code and Codex used today, in the last 7 days or 30 days,
and **what those tokens would cost at API prices**, per tool and per model, with a small bar for each of
the last 7 days.

- **"At API prices"** means what you'd pay if you used the same tokens through Anthropic's or OpenAI's
  API. On a Claude or ChatGPT plan you pay your plan price, not this; it shows how much you get out of it.
- Tokens include cache reads and writes, which is why the numbers get big.
- A model Rulose has no price for shows its tokens and "–" (and the total gets a "+").
- Rulose reads the token counts Claude Code and Codex save on your Mac, only while the AI panel is open.
  It never reads your conversations, and nothing leaves your Mac. The first time can take a few seconds
  if you use them a lot.

---

## The Rulose window

The window button at the bottom of the menu opens Rulose as a normal window, with an icon in the Dock while it's open. It shows
the same things as the menu; the icons on the left open Servers, CPU, Memory, AI, databases, Redis and Tools in place.

## The desktop widget

A small window on your desktop with the numbers you choose (CPU, memory, swap, load, disk, battery,
dev servers, Claude, Codex), two to a row. They mean exactly what they mean in the menu. Click it to
open the full view; pin it to keep it above other windows.

---

## Rulose itself

The footer shows **Rulose's own CPU and memory**, so you can see that the monitor isn't the thing
slowing your Mac down. It's usually well under 1% CPU.
