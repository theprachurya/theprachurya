<p align="center">
  <img src="assets/header.svg" alt="Kokiri Woods clearing and signpost for Prachurya Subhasmita" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/theprachurya?tab=followers"><img src="https://img.shields.io/github/followers/theprachurya?style=flat-square&logo=github&logoColor=ebe3c8&label=followers&labelColor=0f1714&color=182520" alt="GitHub followers" /></a>
  <a href="https://theprachurya.github.io/portfolio/"><img src="https://img.shields.io/badge/portfolio-live-182520?style=flat-square&logo=googlechrome&logoColor=e8be53&labelColor=0f1714" alt="Portfolio" /></a>
  <a href="https://in.linkedin.com/in/prachurya"><img src="https://img.shields.io/badge/linkedin-connect-182520?style=flat-square&logo=linkedin&logoColor=62a3e8&labelColor=0f1714" alt="LinkedIn" /></a>
  <a href="mailto:prachurya119@gmail.com"><img src="https://img.shields.io/badge/email-prachurya119@gmail.com-182520?style=flat-square&logo=gmail&logoColor=56c278&labelColor=0f1714" alt="Email" /></a>
</p>

<p align="center">
  <sub><a href="#about">about</a> · <a href="#selected-work">selected work</a> · <a href="#tools--stack">tools &amp; stack</a> · <a href="#elsewhere">elsewhere</a></sub>
</p>

<br />

<h2 id="about">About</h2>

<table>
  <tr>
    <td width="44%" valign="top">
      <img src="assets/quest-card.svg" alt="Adventurer Ledger profile card for Prachurya" width="100%" />
    </td>
    <td width="56%" valign="top">
      <p>Hi, I’m <strong>Prachurya</strong> — a final-year Computer Science (AI &amp; ML) student at SRMIST building local-first web software, computer vision pipelines, and desktop tooling on Linux.</p>
      <p>I like software that starts fast, stays usable offline, and surfaces failure modes instead of hiding them. Most of my recent work sits between Next.js and React apps backed by IndexedDB or PostgreSQL RPCs, Python vision pipelines with explicit confidence gates, and tuning my Hyprland desktop around <em>Ocarina of Time</em>.</p>
      <br />
      <ul>
        <li><strong>Local-first by habit</strong> — IndexedDB caches, atomic JSON/SQLite state, and deterministic fallbacks before network sync.</li>
        <li><strong>Inspectable ML</strong> — modality reliability gates, blur and SNR diagnostics, and spatial radar debug views instead of bare accuracy numbers.</li>
        <li><strong>Small tools matter</strong> — Quickshell bar widgets and N64 audio cues get as much care as database schemas.</li>
      </ul>
      <br />
      <p><sub><kbd>A</kbd> <kbd>▼</kbd> <kbd>▶</kbd> <kbd>◀</kbd> <kbd>▲</kbd> — most workflows start faster from a terminal and keyboard.</sub></p>
    </td>
  </tr>
</table>

> [!TIP]
> Most interactive apps below work directly from self-contained demos or local storage fallback — no cloud account or API keys needed just to try them out.

<br />

<h2 id="selected-work">Selected work</h2>

A few projects across web systems, computer vision, and Linux customization:

| Project | What it does | Stack |
| :--- | :--- | :--- |
| [**PageTurn**](https://github.com/theprachurya/PageTurn) · [live](https://page-turn-seven.vercel.app) | Offline EPUB reader and commonplace archive with IndexedDB caching, four reading surfaces (including E-Ink and Midnight Study), focus ruler, Web Speech read-aloud, Markdown export, and Supabase buddy reads. | `Next.js 16` · `TypeScript` · `Supabase` |
| [**InkQuest**](https://github.com/theprachurya/InkQuest) | Student workspace uniting a Today command center, cross-course SM-2 spaced repetition (with Anki `.tsv` export), PDF/DOCX citation-backed RAG mentor, timed quizzes, GPA predictor (4.0 &amp; 10.0), and JSON/MongoDB storage. | `Next.js 16` · `MongoDB` · `BYOK Gemini` |
| [**Saveur**](https://github.com/theprachurya/Saveur) · [live](https://saveur-restaurant-os.vercel.app) | Instant-access Restaurant OS pairing a Dining POS and floor map with a 1-second aging KDS, double-entry inventory ledger via Supabase `FOR UPDATE` RPCs, historical COGS snapshots, and Kasavana &amp; Smith menu matrix. | `React 19` · `TypeScript` · `Supabase` |
| [**VeriGate**](https://github.com/theprachurya/VeriGate) | Reliability-gated audio-visual deepfake detector combining sliding multi-window timeline scoring, per-modality gate weights against blur and SNR dropoffs, calibration, and SHA-256 chain-of-custody checks. | `Python` · `PyTorch` · `FastAPI` |
| [**SightLine**](https://github.com/theprachurya/SightLine) | Driver-assistance simulation combining YOLOv8, ByteTrack, optical flow, relative MiDaS depth, a 2D bird's-eye spatial radar HUD, and CSV/PDF session reports. | `Python` · `FastAPI` · `React` |
| [**Ocarina of Time — Omarchy**](https://github.com/theprachurya/ocarina-of-time-omarchy) | Reproducible *Legend of Zelda: Ocarina of Time* rice for Omarchy (Hyprland + Quickshell) with Kokiri &amp; Triforce styling, custom Hyprcursor/XCursor pack, bar menu, and synthesized N64 song cues. | `Hyprland` · `QML` · `Bash` |

<sub>Also maintained: [**portfolio**](https://github.com/theprachurya/portfolio) ([live](https://theprachurya.github.io/portfolio/)) — a static single-file project index synced live with the GitHub REST API.</sub>

<br />

<details>
<summary>Notes on how I structure builds &amp; GitHub activity</summary>

<br />

```mermaid
flowchart LR
    A[Constraints & schema] --> B[Local storage / RPC core]
    B --> C[Failure gates & diagnostics]
    C --> D[Keyboard-first UI]
```

- Web projects start from local persistence or SQL transactions first, then layer Realtime sync or external APIs cleanly on top.
- ML/vision projects separate model inference from signal-quality diagnostics so unreliable frames don't quietly poison predictions.

<p align="center">
  <a href="https://github.com/DenverCoder1/github-readme-streak-stats">
    <img src="https://streak-stats.demolab.com/?user=theprachurya&amp;background=0f1714&amp;border=2d4438&amp;ring=e8be53&amp;fire=56c278&amp;currStreakLabel=e8be53&amp;sideLabels=ebe3c8&amp;currStreakNum=fbf6e4&amp;sideNums=ebe3c8&amp;dates=8ea396" alt="GitHub contribution streak" width="54%" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/anuraghazra/github-readme-stats">
    <img src="https://github-readme-stats.vercel.app/api?username=theprachurya&amp;show_icons=true&amp;hide_rank=true&amp;bg_color=0f1714&amp;border_color=2d4438&amp;title_color=e8be53&amp;text_color=ebe3c8&amp;icon_color=68d6e3" alt="GitHub activity stats" width="49%" />
  </a>
  <a href="https://github.com/anuraghazra/github-readme-stats">
    <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=theprachurya&amp;layout=compact&amp;bg_color=0f1714&amp;border_color=2d4438&amp;title_color=e8be53&amp;text_color=ebe3c8" alt="Top languages" width="49%" />
  </a>
</p>

</details>

<br />

<h2 id="tools--stack">Tools &amp; stack</h2>

<p align="center">
  <img src="assets/toolkit.svg" alt="Workshop shelves displaying languages, frameworks, and databases" width="100%" />
</p>

<br />

<h2 id="elsewhere">Elsewhere</h2>

| Place | What’s there |
| :--- | :--- |
| [**Portfolio**](https://theprachurya.github.io/portfolio/) | Project architecture breakdowns and live GitHub repository index |
| [**LinkedIn**](https://in.linkedin.com/in/prachurya) | Background, education, and work history |
| [**Email**](mailto:prachurya119@gmail.com) | `prachurya119@gmail.com` — best route for engineering roles or project chats |
| [**Omarchy Rice**](https://github.com/theprachurya/ocarina-of-time-omarchy) | Screenshots, `install.sh`, and `revert.sh` for my Hyprland desktop setup |

<br />

<p align="center">
  <img src="assets/footer.svg" alt="Thanks for stopping by — safe travels through hyrule" width="100%" />
</p>
