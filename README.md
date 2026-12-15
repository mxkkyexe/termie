<p align="center">
  <img src="https://raw.githubusercontent.com/mxkkyexe/termie/main/media/readme/banner.png" alt="termie: your computer's terminal on your iphone" width="100%">
</p>

<p align="center">
  <a href="https://mxkkyexe.github.io/termie/"><b>website</b></a> ·
  <a href="#install">install</a> ·
  <a href="#what-it-does">what it does</a> ·
  <a href="#how-it-connects">how it connects</a> ·
  <a href="#the-helper">the helper</a> ·
  <a href="#questions">questions</a>
</p>

<br>

Termie puts the tmux sessions on your computer in your pocket. It reaches your Mac or Linux machine over
[Tailscale](https://tailscale.com) and plain SSH, and it reads Claude Code, Codex and OpenCode as
conversations you can follow and answer with a tap.

There's no account and no Termie server in between: the phone talks straight to your own SSH server on your tailnet.

> [!NOTE]
> The iPhone app is in private testing ahead of its App Store release. This repo holds the website, the installer
> and `termie`, the small helper that runs on your computer.

<br>

## install

On your computer (a Mac, Linux, or Windows inside WSL), run one command:

```sh
curl -fsSL https://mxkkyexe.github.io/termie/install.sh | sh
```

It checks what's missing, installs the helper to `~/.local/bin/termie` and shows a QR code. Open Termie on your
phone and scan it. That's the whole setup.

**You'll need**

- [Tailscale](https://tailscale.com/download) on the computer and on your phone, signed in to the same tailnet
- SSH turned on (Remote Login on a Mac; `openssh-server` on Linux)
- tmux, for sessions that keep running while you're away

The installer checks the rest and tells you exactly what to fix.

<br>

## what it does

<table>
  <tr>
    <td width="300" align="center"><img src="https://raw.githubusercontent.com/mxkkyexe/termie/main/media/readme/sessions.gif" alt="the home screen listing four tmux sessions, one agent waiting for an answer" width="260"></td>
    <td>
      <h3>see which agent is waiting for you</h3>
      <p>Home lists every tmux session on your computer, with its windows and when it was last used. A session
      running a coding agent shows whether that agent is working, idle or waiting for your answer, and the
      header counts the sessions that need you.</p>
      <p>Pair more than one computer and switch between them from the same list.</p>
    </td>
  </tr>
  <tr>
    <td>
      <h3>read your coding agent as a conversation</h3>
      <p>Run Claude Code, Codex or OpenCode in a pane and follow it as a chat. Each step and each diff gets its
      own card, and its questions and permission prompts turn into buttons you answer with a tap.</p>
      <p>When an agent in another pane is waiting, a mint mark pulses beside the pane counter, and the pane
      manager marks the exact pane.</p>
    </td>
    <td width="300" align="center"><img src="https://raw.githubusercontent.com/mxkkyexe/termie/main/media/readme/chat.gif" alt="a claude code session shown as a chat, with a reply being typed" width="260"></td>
  </tr>
  <tr>
    <td width="300" align="center"><img src="https://raw.githubusercontent.com/mxkkyexe/termie/main/media/readme/usage.gif" alt="the usage rings opening a sheet with five-hour and weekly bars for codex and claude" width="260"></td>
    <td>
      <h3>know how much of your plan is left</h3>
      <p>A ring for each agent sits on the home screen, the fullest one first. Near the limit it turns red and
      pulses.</p>
      <p>Tap the rings for the five-hour and weekly bars, when each one resets, and a mark where an even pace
      would put you right now.</p>
    </td>
  </tr>
  <tr>
    <td>
      <h3>browse the folder your session is in</h3>
      <p>Open the files of the pane you're in without leaving it. Copy and paste files, show hidden ones, and open
      a file to read it.</p>
    </td>
    <td width="300" align="center"><img src="https://raw.githubusercontent.com/mxkkyexe/termie/main/media/readme/files.gif" alt="the file browser opening a project folder and a source file" width="260"></td>
  </tr>
  <tr>
    <td width="300" align="center"><img src="https://raw.githubusercontent.com/mxkkyexe/termie/main/media/readme/reconnect.gif" alt="the connection dropping and termie reconnecting by itself" width="260"></td>
    <td>
      <h3>pick up where you left off after losing signal</h3>
      <p>Termie reconnects by itself as soon as it can. tmux kept everything running on your computer while you
      were away, so nothing is lost when you walk into a lift.</p>
    </td>
  </tr>
</table>

**Everything else you'd want from a terminal on a phone**

- a full terminal with a key bar for <kbd>ctrl</kbd> <kbd>esc</kbd> <kbd>tab</kbd> <kbd>alt</kbd>, arrows and paste
- swipe between panes, pull from the right edge for a new one, and manage windows from the tab bar
- ten themes, from the default mist to Nord, Gruvbox, Kanagawa and Lumon, and three fonts
- haptics tuned for each action
- an optional lock that opens with however you unlock your phone

<br>

## how it connects

```text
  iPhone ──── Tailscale ────▶ your computer's SSH server ──▶ termie gateway ──▶ tmux
```

- **Nothing new listens on the network.** The phone reaches your computer through its ordinary SSH server, on
  your tailnet only.
- **Pairing uses a one-time code.** `termie pair` shows a QR code that works once, for one phone, for ten
  minutes. The phone makes its own SSH key on the device and sends only the public half.
- **The phone's key is fenced in.** Its line in `~/.ssh/authorized_keys` accepts connections only from Tailscale
  addresses, with port, agent and X11 forwarding turned off. The helper only edits lines it added itself, and
  `termie revoke` removes them.
- **No middleman.** There is no Termie account, cloud service or relay. Your sessions travel between your
  phone and your computer, encrypted by SSH inside Tailscale's encrypted network.

<br>

## the helper

`termie` is one Python 3 file that uses only the standard library, plus `qrencode` to draw the pairing code.

| command | what it does |
| --- | --- |
| `termie pair` | show a one-time QR code for a phone (ten minutes, one phone) |
| `termie devices` | list the phones paired with this computer |
| `termie revoke NAME` | unpair a phone and remove its key |
| `termie install` | copy the helper to `~/.local/bin/termie` and set up the usage rings |
| `termie usage` | print the usage limits the app shows, as JSON |
| `termie statusline off` | stop reading Claude Code's limits and put your own status line back |

**To update the helper,** run the install line again.

**Where the usage rings come from:** for Claude Code, the helper is set as Claude Code's status line, which
receives your plan's limits while Claude Code runs. If you already had a status line, the helper keeps it and
runs it for you. For Codex, it reads the limits Codex writes into its own session logs. Nothing is sent
anywhere else.

<br>

## questions

<details>
<summary><b>does it work on windows?</b></summary>
<br>
Yes, inside WSL. Install Ubuntu from the Microsoft Store, then install Tailscale and OpenSSH inside it, and run the
install line there.
</details>

<details>
<summary><b>can I use tailscale ssh?</b></summary>
<br>
No. Tailscale SSH answers on port 22 itself and ignores <code>authorized_keys</code>, so pairing can't work through
it. Turn Tailscale SSH off on that computer and let your normal SSH server answer. The installer tells you
when this is the problem.
</details>

<details>
<summary><b>do I need a coding agent to use it?</b></summary>
<br>
No. Termie works as a terminal for any shell or program in tmux. The chat view appears for Claude Code, Codex
and OpenCode, and the usage rings for Claude Code and Codex.
</details>

<details>
<summary><b>what does it cost?</b></summary>
<br>
Nothing. Termie is free, with no ads and no account.
</details>

<br>

---

<sub>Tailscale, Claude Code, Codex and OpenCode are trademarks of their respective owners. Termie is an independent
app and is not affiliated with or endorsed by them. © 2026 mxkkyexe. All rights reserved.</sub>
