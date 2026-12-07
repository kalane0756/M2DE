# M2DE — Mango's 2D Engine

**A free, beginner-friendly browser workspace for creating websites and 2D mini-games with visual tools or real code.**

[Open M2DE](https://kalane0756.github.io/M2DE/) · [GitHub repository](https://github.com/kalane0756/M2DE)

> **Current Web Edition:** Beta v1.2.85 — Junior Update

Mango's 2D Engine (M2DE) is a browser-based creative workspace designed to help beginners learn by making things. Users can start with visual building tools, templates, and ready-made commands, then inspect and edit the HTML, CSS, and JavaScript behind their projects.

M2DE aims to make coding more approachable without hiding the underlying code or taking control of users' creations.

## Current features

### Create and build

- Create a project from a blank page, a template, or a starter kit.
- Switch between Visual Mode and Code Mode.
- Write and edit real HTML, CSS, and JavaScript.
- Work with multiple project tabs in the Create workspace.
- Preview projects in isolated browser frames, with quick preview and live-preview workflows.
- Inspect, customize, drag, and resize selected interface elements using the layout tools.
- Use ready-made web and 2D game commands, including Canvas, game loops, movement, collision, gravity, particles, camera follow, tilemaps, sprite animation, HUD elements, and simple enemy behavior.
- Export projects as `.html` files and import existing `.html` files.

### Learn

- Follow the built-in web and 2D game course, with interactive practice in the editor.
- Explore the command guide to understand what the ready-made snippets do.

### Assets and creative tools

- Browse built-in assets and reusable commands.
- Use the 8-bit sound generator built with the browser's Web Audio API.
- Use the built-in toolbox and offline-oriented packs for common web and game-building tasks.

### Community

- Browse and create community posts, share projects, and view published user works.
- Use the forum locally; remote forum synchronization is available through the configured M2DE Worker service when connected and signed in.

## Editions and roadmap

The currently published Web Edition focuses on **HTML, CSS, JavaScript, and browser-based 2D projects**.

M2DE's longer-term direction is to become a multi-language and multi-engine creation platform. The following are planned areas, **not features of the current Beta v1.2.85 Web Edition**:

- **Python** — beginner-friendly general-purpose programming.
- **Lua / Luau** — standard Lua learning and Roblox scripting. Roblox-specific scripts must be tested in Roblox Studio; a browser editor is not a replacement for Roblox Studio.
- **C and C++** — native and systems-oriented programming.
- **C#** — application and game programming.
- **MGE (Mango's Game Engine)** — a planned first-party game engine.
- **MLBE (Mango's Logical Bots Engine)** — a planned first-party environment for logic and bot-oriented projects.

The Create area is intended to evolve into a project-type and language selector as these environments become available. An option should only be described as supported when its editor and required runtime have actually been implemented.

## Run M2DE

The current Web Edition is distributed as a single-file web application. The main application file is `index.html`; no package installation or build step is required for the current edition.

### Local development and deployment

The official hosted Web Edition is the recommended way to use M2DE: [Open M2DE](https://kalane0756.github.io/M2DE/).

For the project owner and maintainers who have permission to work with the proprietary source, the current edition is a single-file app. Open `index.html` in a modern browser; no package installation or build step is required. Guest editing and local project storage can work without signing in. GitHub sign-in, Gemini AI, and remote community services require an internet connection.

The repository is public for viewing, but the source is proprietary. Do not clone, copy, modify, or republish its contents unless you are the copyright holder or have permission to do so.

Authorized maintainers can publish the site through **GitHub Settings → Pages**, using the `main` branch and repository root as the publishing source.

## Accounts, storage, and privacy

M2DE supports guest use and optional GitHub sign-in. These functions should be understood separately from project storage:

- **Local workspace data:** Projects, editor settings, profile details, and other workspace data are primarily stored in the current browser using `localStorage`. This data does not automatically sync between browsers or devices.
- **Backups and exports:** Use the JSON backup/restore tools to back up M2DE data. Export individual web projects as `.html` files and keep separate copies of important work.
- **GitHub sign-in:** The Web Edition supports optional GitHub OAuth through an M2DE Cloudflare Worker. The integration checks for a verified GitHub email and uses an expiring session. You do not create or store an M2DE password. Sign-in requires an internet connection and the Worker service to be available.
- **No automatic project cloud storage:** GitHub sign-in does not itself upload or synchronize locally saved projects. The Cloud Storage plans shown in the application are marked **Coming Soon**.
- **Community service:** When the Worker-backed forum is configured and available, community posts can be synchronized with the remote forum service. Local browser storage is also used by the Web Edition.
- **Gemini AI:** The optional Gemini API key is stored locally in the browser. When you use AI Assist, the prompt and relevant project content are sent to Google's Gemini API. Do not submit passwords, private keys, personal data, or confidential code. Google's API terms, availability, limits, and any charges apply.
- **Browser data:** Clearing site data or using a different browser profile can make locally stored projects and settings unavailable. Keep external backups.

M2DE is a creative and learning tool. It is not a copyright-registration service and does not guarantee legal protection for a project. Users are responsible for keeping backups and checking the rights and licenses of materials they add to their work.

## Technology

The current Web Edition uses:

- HTML, CSS, and JavaScript in a single-file browser application.
- Browser `localStorage` for local workspace persistence.
- Browser Canvas and Web Audio APIs for creative and game features.
- An optional Cloudflare Worker for GitHub OAuth and remote community features.
- Optional Google Gemini API integration when configured by the user.

M2DE's own Web Edition does not require a package manager or a build process. Projects created with M2DE may optionally reference third-party libraries or remote assets; those resources can have separate license terms and may require an internet connection.

## Credits and acknowledgements

- **Mk59** — creator, owner, and copyright holder of Mango's 2D Engine (M2DE).
- **Google Gemini** — acknowledged as an AI-assisted development tool used during implementation. This acknowledgement does not make Google or Gemini a co-owner, copyright holder, or independent author of M2DE.
- **tama66** — creator of the castle landscape photograph `tama66-castle-10573188.jpg`, used under the Pixabay Content License with attribution.
- **Third-party libraries and services** — any third-party library, API, service, or asset used by a project retains its own ownership and license terms.
- **User-created content** — users retain ownership of their original projects and uploaded assets. A license selected for a user's project applies to that project only; it does not grant a license to M2DE or to other users' work.

## License

M2DE's original source code, branding, user interface, documentation, and original assets are proprietary materials owned by **Mk59** and are **All Rights Reserved**. This repository is public for viewing and reference, but public visibility does not grant permission to reproduce, redistribute, modify, or commercially use M2DE's proprietary materials. Permission must be obtained from the copyright holder unless an exception applies under applicable law.

See [`LICENSE`](./LICENSE) for the repository's rights notice. Third-party materials and user-created projects are separate and remain subject to their respective owners' rights and licenses.

## Feedback

For feedback, bug reports, or suggestions, open an issue in the [GitHub repository](https://github.com/kalane0756/M2DE) and include clear steps to reproduce any reported problem.

---

**M2DE — Make something. Learn from it. Keep control of your code.**
