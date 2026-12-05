# Bryan, Montarx

I am a solo Linux developer. I build **local-first, privacy-respecting AI apps** with [Grok Build](https://grok.com) and Grok Bot: software that runs on your machine, keeps your writing and your table there, and does not need an account to start.

---

## Tableforge

**A local, offline-first AI Dungeon Master for D&D 5e — the rules engine owns the numbers, not the model.**

Host the table on one Linux computer. A local language model narrates and plays NPCs; a rules engine decides every attack, save, and hit point. Friends join from a phone or a browser. Nothing has to leave the machine.

- The DM calls tools for spells and monsters instead of guessing, and cites the SRD sections it used
- Battle maps, fog of war, server-authoritative 3D dice, and a different voice for each NPC
- Long-session memory with a canon ledger, plus a referee for freeform actions
- Campaigns lock to SRD 5.1 or SRD 5.2.1, and the app ships as a Linux AppImage

[Source](https://github.com/MontarxDev/tableforge-public)

[![The DM view: battle map, combat tracker, dice, and the table log](https://raw.githubusercontent.com/MontarxDev/tableforge-public/main/docs/img/dm-table-screen.png)](https://github.com/MontarxDev/tableforge-public)

## DreamCatcher

**A local AI writing desk for Linux. The manuscript changes only when you apply a suggestion.**

Write offline with Ollama. Optional Grok for prose and Visualize images. Suggestions land in History; they never silently rewrite the open chapter.

- Story Bible, Analyze Story, Continuity Coach, and a world map — reviewed before they apply
- Project export as a plain `.zip` (API keys are never included)
- Local voice dictation with Whisper
- Shipped as an AppImage and a `.deb`

[Source](https://github.com/MontarxDev/dreamcatcher-public) · [Linux downloads](https://github.com/MontarxDev/DreamCatcher-releases)

[![Projects on the DreamCatcher home screen](https://raw.githubusercontent.com/MontarxDev/dreamcatcher-public/main/docs/guide/img/home.png)](https://github.com/MontarxDev/dreamcatcher-public)

## Wingman

**A private AI assistant server for a team of about 10 to 50 people, installed on a machine you control.**

Models run on that computer. People sign in with Microsoft Entra ID or on-premises Active Directory. A shared folder for each directory group is searchable only by that group.

- Open WebUI with Ollama or optional vLLM, plus Docling for office documents
- MFA, an audit log, and an admin console — the web page itself has no shell and no Docker socket
- Knowledge sources stay group-gated; credentials are encrypted
- Packaged as a `.deb` for Ubuntu 24.04

[Source](https://github.com/MontarxDev/wingman) · [Installer](https://github.com/MontarxDev/wingman-download)

[![The Wingman admin console: models and engine, running on this server](https://raw.githubusercontent.com/MontarxDev/wingman/main/docs/images/admin-models.png)](https://github.com/MontarxDev/wingman)

## Scrivenfell

**[words.montarx.com](https://words.montarx.com) — a tile-spelling word-battle adventure that runs in the browser, including offline.**

Spell words to defeat papercraft foes across 100 levels and 10 worlds.

---

## How I build with Grok

Grok Bot is my coordinator. It breaks work into tasks, runs coding agents on the repos, and sends Linux builds through testers and reviewers before anything is merged. I ship AppImages and `.deb` packages. Tableforge's portraits, monster art, and scene backdrops are generated with Grok Imagine.

## What I'd build next with Grok

Keep tightening Tableforge's live table — memory, rules trust, and maps — as we play it. Deepen DreamCatcher's Story Bible (including series-shared bible) and manuscript export. Keep Wingman straightforward to install and operate on a small team's own server.

## Stack

TypeScript and React in the desktop and web apps, Rust (Tauri) in DreamCatcher, Python and Docker in Wingman. Local models through Ollama. Linux first.

Built with Grok.

## Contact

[montarx.com](https://montarx.com) · [@MontarxCEO](https://x.com/MontarxCEO)
