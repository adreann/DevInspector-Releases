<div align="center">

<img src="images/icon.png" width="96" alt="">

# DevInspector

**A Windows app that audits websites and code, and shows what to fix first.**

![Version 0.2.0](https://img.shields.io/badge/version-0.2.0-e02616)
![Windows 11](https://img.shields.io/badge/Windows-11-17110f)
![Private, access on request](https://img.shields.io/badge/access-on_request-17110f)

[What it does](#what-it-does) · [Built with](#built-with) · [**Ask for access**](#want-to-use-it)

<picture>
  <source media="(prefers-color-scheme: light)" srcset="images/audit-light.jpg">
  <img src="images/audit.jpg" alt="An audit of a demo shop: score 59 of 100, a bar for each of the 15 modules, and a critical finding with the line of code, why it matters and how to solve it">
</picture>

</div>

> [!IMPORTANT]
> **DevInspector is private.** There is no public download, and the source code is not published. If you would like to use it, please [contact me first](#want-to-use-it).

## What it does

Point it at a folder, a ZIP archive, a website or a public GitHub repository. It runs real scanners on your own PC and gives one score, with every finding traced to a line of code or a place on the page.

| Area | Modules |
|---|---|
| **Security and release** | Cybersecurity, privacy, deployment |
| **Interface** | Design, responsive layout, accessibility, browser compatibility |
| **Code** | Code quality, testing, architecture, API, database |
| **Live site** | Performance, SEO, site inspection |

### See whether it got better

Audit again after your changes. DevInspector lists what was resolved, what is new and what remains, and saves reports as PDF, HTML or JSON.

<img src="images/compare.jpg" alt="Before and after: the score rises from 59 to 89, with the change for each module">

### AI only when you ask

Claude, Gemini, ChatGPT, DeepSeek or a model on your own PC can explain a finding or draft a fix. Secrets are taken out first, and you see the text before it is sent. AI never changes a score, and a file only changes after you approve the exact edit.

<img src="images/providers.jpg" alt="The AI providers page, with what happens to your code explained beside the settings">

<sub>The screenshots show a small demo shop with mistakes put in on purpose.</sub>

## Built with

| Part | Technology |
|---|---|
| Interface | React, TypeScript, Tailwind CSS |
| Desktop shell | Tauri 2, Rust |
| Audit engine | Python, FastAPI, SQLite |
| Scanners | Opengrep with its own rules, ESLint, Ruff, Gitleaks, OSV-Scanner, Lighthouse, axe-core, Playwright |

## Want to use it?

Please message me **before** using DevInspector, and tell me who you are and what you would like to audit. If it is a good fit, I will send you the installer myself.

- **WhatsApp:** [send me a message](https://wa.link/icdp6r)
- **LinkedIn:** [Adrian on LinkedIn](https://www.linkedin.com/in/muhammad-aqiff-adrian-206447228/)
- **Portfolio:** [adreann.github.io/Adrian-Portfolio](https://adreann.github.io/Adrian-Portfolio/)

## Licence

All rights reserved. DevInspector is not open source: you may not use, copy, share or sell it without my written permission. See [LICENSE](LICENSE). The open source parts inside it keep their own licences, which are listed in the app.
