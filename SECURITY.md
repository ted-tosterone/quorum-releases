# Security Policy

Quorum is a desktop app for macOS and Windows. It runs on your own computer. This page explains how to report a security problem and what we do with the report.

## Reporting a vulnerability

Please **do not** open a public GitHub issue for a security problem.

Email **mtuan.nguyen95@gmail.com** with the subject line starting with `[security]`. Please include:

- the Quorum version (Settings > About) and your OS
- what an attacker could do, and the steps to reproduce it
- any proof of concept, logs or screenshots (remove your own API keys and tokens first)

What happens next:

- We confirm we received it within **3 working days**.
- We tell you whether we can reproduce it, and our plan, within **10 working days**.
- We fix confirmed problems in the next release, and sooner for serious ones. The release notes credit you by name if you want that.
- Please give us a reasonable time to ship a fix before you talk about it publicly. We will agree on a date with you.

We do not take legal action against people who report in good faith, stay within their own computer and data, and do not access other people's data.

## Supported versions

Only the latest release gets security fixes. The app tells you when a new version is out.

## In scope

- The Quorum app (macOS `.dmg`, Windows `Setup.exe`) downloaded from hyperquorum.com or this repository's Releases
- The local web interface the app opens on `127.0.0.1`
- Invite links (same Wi-Fi and Internet links)
- The license and update checks to `api.hyperquorum.com`

## Out of scope

- Problems in the AI providers' own CLIs or services (Anthropic, OpenAI, Google and others). Please report those to the provider.
- Attacks that need someone who is already logged into your computer as you
- Denial of service by flooding, social engineering, or physical access
- Third-party services you connect yourself (Slack, Facebook, WordPress and others)

## How Quorum protects you (short version)

- **Local first.** Chats, files, memory and settings stay on your computer. There is no Quorum account, no usage tracking, and no server of ours that keeps your chats or files.
- **Keys stay on your computer.** API keys and logins are stored in files only your user account can read. A key is sent only to its own provider.
- **The app listens only on your computer.** The interface runs on `127.0.0.1`. Internal tools use a per-launch secret, so other programs and web pages cannot drive Quorum. Sharing a room opens one extra guest door (your Wi-Fi or an encrypted Cloudflare link) only while you share.
- **You approve what goes public.** Every email send and every social post (Facebook, Instagram, TikTok, WordPress, X, Zalo OA) shows an approval card with the exact content first. These can never be set to "always allow".
- **You decide what agents may touch.** Each room works in the folders you give it, and you choose per room whether agents may edit files or run commands. Quorum's own file tools refuse paths outside those folders. Allowed commands run as your user, so turn commands off for rooms that do not need them.
- **Guests see only their room.** Invite links are random and checked in constant time. Repeated wrong guesses from one address are blocked.
- **Signed licenses.** Premium keys are signed (Ed25519) and checked on your computer.
- **Verified downloads.** Helper tools Quorum downloads for you (Node.js, cloudflared) are checked against the publisher's checksum before use.
- **No data in the daily checks.** The update check sends nothing about you, not even your version. The license check sends only the key's ID and a computer ID hashed together with that key.

The full list of what leaves your computer is on https://hyperquorum.com/security and in the app: Settings > About > Privacy.

## Code review

Quorum's source code is not public. Businesses that need to review it can ask for a review under NDA at mtuan.nguyen95@gmail.com. Each release lists the SHA256 checksum of every file and links its VirusTotal scan.
