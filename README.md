# Montarx

I'm Bryan, a solo Linux developer at [Montarx](https://montarx.com). I build local-first, privacy-respecting apps with Grok, using Grok Build and Grok Bot.

## Tableforge

**A local, offline-first AI Dungeon Master and tabletop app for D&D 5e.**

One person hosts the table on their own computer. A local language model narrates as the Dungeon Master, while a rules engine owns the numbers: dice, hit points, initiative, and inventory. Friends join from a phone or a browser. Nothing has to leave the machine.

- A local LLM through Ollama calls tools for rules, spells, and monsters instead of guessing, and a rules engine decides every number
- Battle maps on a 5-foot grid, server-authoritative 3D dice, phone character sheets, and a different voice per NPC
- Campaigns lock to the SRD 5.1 or SRD 5.2.1 rules, and the app ships as a Linux AppImage

[Source](https://github.com/MontarxDev/tableforge-public)

[![The DM view: battle map, combat tracker, dice, and the table log](https://raw.githubusercontent.com/MontarxDev/tableforge-public/main/docs/img/dm-table-screen.png)](https://github.com/MontarxDev/tableforge-public)

## DreamCatcher

**A local AI writing app for Linux, shipped as an AppImage and a .deb.**

A novelist stays in the manuscript. AI suggestions land in History and change the chapter only when they are applied. It runs offline with Ollama first; Grok is optional for text and Visualize images.

- Story Bible, Analyze Story, Continuity Coach, and a world map — proposals are reviewed before they apply
- Project export as a plain `.zip` (API keys are never included); import manuscripts from `.txt`, `.md`, `.docx`, `.pdf`, and `.rtf`
- Local voice dictation with Whisper

[Source](https://github.com/MontarxDev/dreamcatcher-public) · [Linux downloads](https://github.com/MontarxDev/DreamCatcher-releases)

[![The DreamCatcher editor: manuscript, Story Bible, and History](https://raw.githubusercontent.com/MontarxDev/dreamcatcher-public/main/docs/guide/img/editor.png)](https://github.com/MontarxDev/dreamcatcher-public)

## Wingman

**A private, self-hosted AI assistant server for a team of about 10 to 50 people.**

Models run on the machine you install it on. People sign in with Microsoft Entra ID or on-premises Active Directory. A shared folder for each directory group is searchable only by that group.

- Open WebUI with Ollama or optional vLLM, Docling for office documents, and group-gated knowledge
- MFA, an audit log, and an admin console — the web page itself has no shell and no Docker socket
- Packaged as a `.deb` for Ubuntu 24.04

[Source](https://github.com/MontarxDev/wingman) · [Installer](https://github.com/MontarxDev/wingman-download)

[![The Wingman admin console: models and engine, running on this server](https://raw.githubusercontent.com/MontarxDev/wingman/main/docs/images/admin-models.png)](https://github.com/MontarxDev/wingman)

## Scrivenfell

**[words.montarx.com](https://words.montarx.com) — a tile-spelling word-battle adventure that runs in the browser, including offline.**

Spell words to defeat papercraft foes across 100 levels and 10 worlds.

## Stack

TypeScript and React in the desktop and web apps, Rust (Tauri) in DreamCatcher, and Python and Docker in Wingman. Local models through Ollama. Linux first: AppImages, `.deb` packages, and a browser game.

Built with Grok.

## Contact

[montarx.com](https://montarx.com) · [@MontarxCEO](https://x.com/MontarxCEO)
