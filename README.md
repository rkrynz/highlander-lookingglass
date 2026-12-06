<p align="center">
  <img src="assets/banner.png?v=2" alt="Highlander Looking Glass banner" width="100%">
</p>

# Highlander Looking Glass

**See Through the Scam.**

A phishing URL scanner built to help UC Riverside students identify suspicious links and avoid online scams.

Created for **Cutie Hack 2026**.

[Live Website](https://highlander-lookingglass.netlify.app) · [GitHub Repository](https://github.com/rkrynz/highlander-lookingglass)

---

## About

Highlander Looking Glass is a cybersecurity tool designed to make phishing detection simple and accessible.

Users can paste a website link into the scanner to check for suspicious URL patterns, potential impersonation attempts, and known security threats.

The goal is to help students recognize phishing attempts before entering personal information or passwords.

---

## Features

- **URL Scanner** — Checks URLs for suspicious patterns before displaying results.
- **UCR Impersonation Detection** — Flags some non-UCR domains containing terms such as `ucr`, `uc-r`, or `rweb`.
- **Brand Impersonation Detection** — Checks for potential Amazon, PayPal, and Microsoft lookalikes, including common typos and suspicious words.
- **Google Safe Browsing** — Checks submitted URLs against Google's database of known threats.
- **Risk Guidance** — Explains detected warning signs and suggests precautions.
- **Responsive Design** — Works on desktop and mobile devices.

---

## Tech Stack

### Frontend

<p>
  <img src="https://skillicons.dev/icons?i=html,css,js" alt="HTML, CSS, JavaScript" />
</p>

HTML · CSS · JavaScript · [tldts](https://github.com/remusao/tldts)

### Backend

<p>
  <img src="https://skillicons.dev/icons?i=netlify,googlecloud" alt="Netlify, Google Cloud" />
</p>

Netlify Functions · Google Safe Browsing API

### Tools

<p>
  <img src="https://skillicons.dev/icons?i=vscode,git,github,figma" alt="VS Code, Git, GitHub, Figma" />
</p>

Visual Studio Code · Git · GitHub · Figma

---

## How It Works

1. Paste a website URL into the scanner.
2. Click **Check Link** or press Enter.
3. The browser parses the URL and checks for patterns such as HTTP instead of HTTPS, UCR-related terms on non-UCR domains, brand lookalikes, `@` credentials, and punycode.
4. The browser sends the URL as JSON in a **POST** request to a Netlify Function.
5. The function validates the request and checks the URL with Google Safe Browsing.
6. The scanner displays the local checks and the Safe Browsing result.

The scanner does not open the submitted website. A result with no detected warning signs does not guarantee that a link is safe.

---

## Setup Instructions

Clone the repository:

```bash
git clone https://github.com/rkrynz/highlander-lookingglass.git
cd highlander-lookingglass
