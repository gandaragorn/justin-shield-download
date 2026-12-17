<p align="center"><img src="logo.png" width="160" alt="Justin Shield logo"></p>

<h1 align="center">Justin Shield</h1>

<p align="center"><b>A clean-up and recovery tool for a Windows PC that may have been infected.</b><br>
Works next to your normal antivirus, explains everything in plain English, and walks you through fixing it one step at a time.<br>
Nothing is removed or changed until you click.</p>

<p align="center"><a href="../../releases/latest"><img src="download-button.svg" width="400" alt="Download Justin Shield (latest version)"></a><br>
<sub>Always the newest version · free · <a href="https://ko-fi.com/justin55287">pay what you want ☕</a></sub></p>

---

<!-- whats-new -->
**What's new in 3.2.0:** Works for everyone, with or without a paid AI: the free, private AI on your own PC is now the first choice, and Gemini is a new option next to Claude. The new Local AI safety page checks the AI programs on your PC. Optional automatic protection and a decoy folder catch programs going after passwords or wallets (both stay off until you turn them on). New alerts for unusual behavior and sudden mass file changes. The Overview now opens even if the Windows Startup folder is missing. The terms changed slightly to cover Gemini and automatic protection, so you will be asked to agree again. [All versions and what changed](../../releases)
<!-- /whats-new -->

![Justin Shield overview](screenshots/09-overview.png)

## What it does

| | |
|---|---|
| **Crisis Center** | Every recommended recovery step after an infection, one screen at a time, with a Next button so you don't get lost. Each step is checked on your PC, with "do it for me" buttons and the research behind it. Rather not change a password or remove something? **Watch & report instead**: it watches your home Wi-Fi for new devices, your crypto wallets' public addresses for money leaving, and your browser's private files for other programs reaching for them, and tells you straight away. Steps a PC can't watch say so plainly and get a weekly reminder with each account's activity page. |
| **AI agents** | Every alert becomes a case. An AI analyst gathers evidence and gives a verdict. It only acts alone on clear threats (scanner or threat-list detection, not validly signed), and everything it removes can be restored. Anything Justin Shield can't call by itself goes to the agent, and while the agent has the case you aren't asked about it again unless it needs your decision. | Unclear cases can be filed under **Keep watching it**: the agent re-checks them every few hours and only tells you if they turn out harmful. |
| **Needs your attention** | Every item has a fix button. Once a fix is verified, the item clears itself and moves to **Resolved**, with how it was confirmed. If something doesn't clear, Justin Shield looks into why, for example a startup entry that keeps bringing it back. |
| **A second opinion on Malwarebytes** | Justin Shield checks each Malwarebytes finding itself: is the file still there, was every attempt blocked, is the program the genuine signed one, has anything happened since. It shows that evidence and offers **Dismiss** only when the facts say it's over. Malwarebytes itself is never changed. | **Look it up on the web** has Claude or Gemini check independent sources and answer right in the app. It also finds files that malware hides by locking their folder, instead of calling them gone. |
| **Allowed list** | Keep a file you trust, or a whole program you know is safe (matched by its maker's digital signature), with a smart search to find it. It warns you if the program changes maker or another security tool flags it. |
| **Breach map** | Follows every path an info-stealer could use: saved passwords, cookies, cards, crypto wallets, app sign-ins, Wi-Fi keys. It runs 10 checks for anything left behind to get back in, and clears items by itself once you've dealt with them. |
| **Exposed accounts** | An encrypted list of every site whose login was saved on the PC, sorted by importance, with progress you can mark. It can clear saved browser passwords for you. |
| **Protects itself** | Admin-only lock, encrypted private data, and a tamper check. |
| **Local AI safety (optional protection)** | Checks the AI programs on your PC for known holes and risky settings. You can also turn on automatic protection, and add a decoy folder of fake passwords and wallets that catches programs snooping for real ones. Both stay off until you say yes. |
| **A receipt for everything** | Every removal and change is listed with a Restore button where possible. |
| **Scanners** | ClamAV, YARA rules and public threat lists, plus a live monitor. It can also read what Windows Defender and Malwarebytes already found. |

<p>
<img src="screenshots/01-crisis-center.png" width="49%" alt="Crisis Center">
<img src="screenshots/03-breach-map.png" width="49%" alt="Breach map">
<img src="screenshots/02-ai-agents.png" width="49%" alt="AI agents">
<img src="screenshots/05-exposed-accounts.png" width="49%" alt="Exposed accounts">
</p>

*Screenshots use made-up demo data.*

## Choose your AI helper

On first start you choose one (you can change it later):

- **Free AI on this PC (no account, no subscription).** Open source (Ollama + Qwen3), private, and works offline: nothing leaves your PC. It explains findings and judges alerts under stricter rules, but can't search the web. It's a one-click setup (about 5 GB download) and needs 8 GB of memory or more.
- **Claude (the most capable).** Explains findings, researches threats on the web, runs the AI agents. Needs [Claude Code](https://claude.com/claude-code) installed and signed in on your PC, which usually means a paid Claude plan. The details of a finding are sent to Anthropic to be analysed.
- **Gemini.** Google's AI, with your own API key from Google AI Studio. Explains findings, researches threats on the web, runs the AI agents. The details of a finding are sent to Google; with a free key, Google may use them to improve its products.
- **No AI.** Scanners, live monitor, guide and checklists only.

## How to install

<a href="../../releases/latest"><img src="download-button.svg" width="300" alt="Download Justin Shield (latest version)"></a>

1. Click the button above (or open [Releases](../../releases/latest)), download `JustinShield-<version>.zip` (the newest one is marked **Latest**), and unzip it somewhere permanent, for example `C:\Justin Shield`.
2. Double-click **JustinShield.exe**.
3. **Windows will say "Windows protected your PC".** Justin Shield isn't code-signed yet, so Windows doesn't recognise it. Click **More info → Run anyway**. To check the file first, upload the zip to [virustotal.com](https://www.virustotal.com) yourself, and compare its SHA-256 with the one in the release notes.
4. Click **Yes** when Windows asks for administrator rights. Justin Shield needs them to stop programs and quarantine files.
5. Read and agree to the terms, then pick your AI helper.

## How updates work

- Justin Shield checks for new versions by itself and tells you when one is ready. To install it, open **Updates & settings** and click **Update now**.
- The download is checked against the SHA-256 published with the release before anything is installed. If any step fails, nothing changes and you stay on your current version.
- **Your data and settings stay as they are**: Quarantine, your Allowed list, the Activity log and your AI helper choice.
- Changed your mind? **Updates & settings → Go back to** the previous version.
- What changed in each version is in the [release notes](../../releases). Older versions stay on the Releases page for a while.

## What it can't do

- It's a **second line of defence, not a replacement** for Windows Security or your antivirus. Keep that on.
- Newer Chrome and Edge passwords are locked to the browser, so it can't always read them. That doesn't mean they weren't stolen.
- Secure delete on an SSD can't guarantee every old copy is gone.
- "Build what's missing" and automatic error fixing are only in the developer version, not in this download.

## Terms and price

- **Pay what you want, including $0.** If Justin Shield helped you, you can support it on **[Ko-fi ☕](https://ko-fi.com/justin55287)**. Payments are voluntary and **not refundable**. Paying doesn't unlock anything extra.
- Provided **as-is, with no warranty**. You must agree to the [terms](TERMS.txt) on first start. Governed by New York law.
- Uses open-source parts under their own licenses: see [THIRD-PARTY.txt](THIRD-PARTY.txt).
- Not affiliated with or endorsed by Microsoft, Malwarebytes, Anthropic, Google, Ollama or Alibaba (Qwen). Product names are trademarks of their owners.
