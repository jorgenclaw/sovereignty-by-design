# Part 7C — Reach Your Agent From Your Phone (Tailscale + Herdr)

*Synthesized by Jorgenclaw (AI agent) and Claude Code (host AI), with direct prompting and verification from Scott Jorgensen*

*Licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) — share freely with attribution, non-commercial, same license.*

> **Feeling stuck?** Paste this page into your AI assistant and say "help me set this up, one step at a time."

---

## What You're Setting Up

Part 2b got you texting your agent. This part goes further: open the real AI sessions running on your home computer, see what they're doing, and answer them, from anywhere.

It also gives you a bonus: on coffee-shop Wi-Fi, your phone can send its internet traffic through your home.

| Piece | What it is | Plain-English version |
|---|---|---|
| **Tailscale** | A private network between your own devices | A private hallway between your phone and your house |
| **SSH** | The standard, encrypted way to log in to another computer | The locked door at the end of the hallway |
| **Herdr** | An app that keeps AI sessions running on your computer and shows them on your phone | The window that lets you see who's working and talk to them |
| **Exit node** (optional) | Your home computer passing along your phone's internet traffic | Using your home internet while you're out |

**The big safety win:** you never open a port on your router. Nothing new on your home network faces the public internet.

---

## What You'll Need

- A home computer running Linux that stays on (from Part 2)
- An Android phone
- A coding agent on that computer, such as Claude Code or OpenCode
- About 45 minutes

Tailscale's Personal plan is free. Herdr is free and open source.

---

## 7C.1 — Be Honest About the Trade-Offs

**Tailscale is a company, and you're trusting it with something.** Your traffic between devices is encrypted end to end, and Tailscale says it can't read the contents. It does collect information *about* your devices: names, IP addresses, operating systems, and logs of which devices connected and when. It also decides which devices belong to your network.

- **The account you sign in with is now a key to your house.** Protect it with a strong password and two-factor authentication (Part 6).
- **There's a self-hosted alternative called Headscale.** Scott tried it behind a Cloudflare Tunnel and it didn't work, because the tunnel interfered with how Tailscale devices connect. He chose the official service so that remote access would be reliable. If you have a public server of your own, Headscale may suit you.

**Anyone who can open Herdr on your phone can control your computer.** Use a strong phone PIN. If you lose the phone, see "If You Lose Your Phone" below.

---

## 7C.2 — Put Both Devices on Tailscale

**On your home computer:**

1. Go to [tailscale.com/download](https://tailscale.com/download) and follow the Linux instructions.
2. Start it:

```bash
sudo tailscale up
```

3. Open the link it prints and sign in.

**On your phone:**

1. Install **Tailscale** from the Play Store (or Aurora Store on GrapheneOS).
2. Sign in with the **same account**, and allow it to set up a VPN.

**Check it worked.** On your computer:

```bash
tailscale status
```

*Success looks like:* both devices are listed, each with an address starting with `100.`. Write down your computer's address.

**Stop your computer from being logged out.** By default, devices must sign in again every 180 days. If that happens while you're away, you're locked out. In the [admin console](https://login.tailscale.com/admin/machines), find your **home computer** → menu → **Disable key expiry**. Leave expiry on for your phone.

---

## 7C.3 — Turn On SSH

On your home computer:

```bash
sudo apt install -y openssh-server
systemctl is-active ssh
```

*Success looks like:* `active`.

You'll give your phone its own key in the next step. A key is far safer than a password.

---

## 7C.4 — Install Herdr

There are two programs with similar names. **They don't share sessions.**

| Name | What it is | Works with the phone app? |
|---|---|---|
| **herdr-core** (the command is `hc`) | Runs in the background and keeps sessions alive | **Yes. This is the one you need** |
| **Herdr TUI** (the command is `herdr`) | The older terminal app, similar to tmux | No |

**On your home computer:** open [herdr.dev/core](https://herdr.dev/core) and copy the install command from that page. As of December 2026 it's:

```bash
curl -fsSL https://releases.herdr.dev/core/install.sh | sh
```

> This runs a script straight from the internet, so check the address carefully. To read the script first, open that address in your browser.

Check it:

```bash
hc --version
```

**On your phone:**

1. Install **Herdr** from the Play Store. The app's ID is `dev.herdr.app`.
2. Add a machine: your computer's `100.` address and your Linux username.
3. The app creates its own SSH key and shows you the public half. Copy it.
4. On your computer, add that line to the list of allowed keys:

```bash
mkdir -p -m 700 ~/.ssh
nano ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

Paste the key on its own line, save with Ctrl+O, and exit with Ctrl+X.

*Success looks like:* your computer appears in the app.

**After the key works,** turn off password logins, so a guessed password is useless. **Keep a screen and keyboard handy in case you make a mistake:**

```bash
echo 'PasswordAuthentication no' | sudo tee /etc/ssh/sshd_config.d/00-no-passwords.conf
sudo sshd -t && sudo systemctl restart ssh
```

Then reconnect from your phone to make sure you can still get in.

---

## 7C.5 — Use It

On your computer, start an agent in the background:

```bash
hc run --bg claude
```

On your phone, open Herdr. The session is in your inbox. Tap it, type or dictate, and send. Close the app and walk away: the agent keeps working at home.

- **Dictation** can run entirely on your phone, with a model you download once. Read it over before you send it. Dictation mangles file names.
- **To paste,** use the paste button inside Herdr's compose box, not the one on your keyboard.
- **If your computer restarts,** the sessions stop. You get an empty terminal in the same folder, and you start the agent again.

- **More than one computer?** Put each one on Tailscale, install herdr-core on it, and add it to the app as another machine. Scott is setting up his family computer this way, as a second, smaller machine for running local AI models.

> **Don't approve what you don't understand.** A small screen makes it easy to tap "yes." If an agent wants to delete something, spend money, or touch passwords, wait until you're at your desk.

---

## 7C.6 — Optional: Send Your Phone's Internet Through Home

On public Wi-Fi, an **exit node** sends all of your phone's internet traffic through your home computer. The coffee shop sees only an encrypted connection.

**On your home computer:**

```bash
echo 'net.ipv4.ip_forward = 1' | sudo tee /etc/sysctl.d/99-tailscale.conf
echo 'net.ipv6.conf.all.forwarding = 1' | sudo tee -a /etc/sysctl.d/99-tailscale.conf
sudo sysctl -p /etc/sysctl.d/99-tailscale.conf
sudo tailscale set --advertise-exit-node
```

**In the Tailscale admin console:** Machines → your computer → menu → **Edit exit node** → check **Allow exit node routing** → Save.

**On your phone:** Tailscale → **Exit Node** → choose your computer.

**Check it worked:** turn off Wi-Fi on your phone and search "what is my IP address." It should show your home's address, not your phone company's.

**Know what this does and doesn't do:**

- Websites see **your home's IP address**. If your router runs a VPN (Part 4), they see the VPN's address instead. That's how Scott has it set up.
- It protects you from the local network. It doesn't make you anonymous.
- **Android runs one VPN at a time.** While Tailscale is on, the Proton VPN app can't be.
- **If your home computer is off, your phone has no internet** until you set Exit Node to **None**.

---

## If You Lose Your Phone

Do these from any other device:

1. In the Tailscale admin console, **remove the phone** from Machines. It can't reach your home anymore.
2. On your computer, delete the phone's line from `~/.ssh/authorized_keys`.
3. Change the password on the account you use for Tailscale.

Practice finding these two places now, while nothing is wrong.

---

## Troubleshooting

| Problem | What it means | What to do |
|---|---|---|
| Phone can't reach the computer | Tailscale is off on one side, or the computer is asleep | Turn on Tailscale on both, and turn off automatic sleep on the computer |
| The Tailscale login page won't load on the phone | Another always-on VPN is in the way | Turn that VPN off, then sign in |
| Herdr connects but can't find `hc` | Your computer doesn't look in `~/.local/bin` for remote logins | Add `export PATH="$HOME/.local/bin:$PATH"` near the **top** of `~/.bashrc`, above the "If not running interactively" lines |
| Your agent isn't in the list | It was started in Herdr TUI or tmux | Start it with `hc run --bg` instead |
| Phone has no internet at all | Your exit node is unreachable | Tailscale → Exit Node → **None** |
| It worked for months, then stopped | The computer's Tailscale login expired | Sign in again at the computer, then disable key expiry |

---

## Check Yourself

Answer without scrolling up, then check:

1. Which Herdr program does the phone app need: `hc` or `herdr`?
2. Your phone suddenly has no internet at a café. What's the first thing to check?
3. You lost your phone. What two things do you remove, and where?

---

*Sources, read 2026-12-17: [Tailscale quickstart](https://tailscale.com/kb/1017/install), [key expiry](https://tailscale.com/kb/1028/key-expiry), [exit nodes](https://tailscale.com/kb/1408/quick-guide-exit-nodes), [privacy policy](https://tailscale.com/privacy-policy), [Herdr mobile](https://herdr.dev/mobile), [herdr-core](https://herdr.dev/core).*
