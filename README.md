from pathlib import Path
from zipfile import ZipFile, ZIP_DEFLATED

base = Path("/mnt/data/kishorsv-emerald-profile")
assets = base / "assets"
assets.mkdir(parents=True, exist_ok=True)

banner = r'''<svg xmlns="http://www.w3.org/2000/svg" width="1200" height="360" viewBox="0 0 1200 360" role="img" aria-labelledby="title desc">
  <title id="title">Kishor S V — AI and Full-Stack Developer</title>
  <desc id="desc">Emerald green and gold technology banner on a deep forest background.</desc>
  <defs>
    <linearGradient id="bg" x1="0" y1="0" x2="1" y2="1">
      <stop offset="0" stop-color="#061A16"/>
      <stop offset=".55" stop-color="#0B2921"/>
      <stop offset="1" stop-color="#142B20"/>
    </linearGradient>
    <linearGradient id="accent" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0" stop-color="#34D399"/>
      <stop offset=".55" stop-color="#A3E635"/>
      <stop offset="1" stop-color="#F5D76E"/>
    </linearGradient>
    <pattern id="grid" width="36" height="36" patternUnits="userSpaceOnUse">
      <path d="M36 0H0V36" fill="none" stroke="#B7E4C7" stroke-opacity=".09" stroke-width="1"/>
    </pattern>
    <filter id="glow"><feGaussianBlur stdDeviation="7" result="blur"/><feMerge><feMergeNode in="blur"/><feMergeNode in="SourceGraphic"/></feMerge></filter>
  </defs>
  <rect width="1200" height="360" rx="26" fill="url(#bg)"/>
  <rect width="1200" height="360" rx="26" fill="url(#grid)"/>
  <circle cx="1030" cy="75" r="170" fill="#10B981" opacity=".12"/>
  <circle cx="1090" cy="300" r="185" fill="#D9F99D" opacity=".07"/>
  <path d="M0 302 C250 238 380 374 660 286 S980 208 1200 258" fill="none" stroke="url(#accent)" stroke-opacity=".48" stroke-width="2"/>
  <path d="M0 324 C250 260 380 396 660 308 S980 230 1200 280" fill="none" stroke="url(#accent)" stroke-opacity=".20" stroke-width="1"/>
  <rect x="72" y="70" width="7" height="220" rx="4" fill="url(#accent)" filter="url(#glow)"/>
  <text x="112" y="150" fill="#F0FDF4" font-family="Inter,Segoe UI,Arial,sans-serif" font-size="68" font-weight="750" letter-spacing="2">KISHOR S V</text>
  <text x="116" y="202" fill="#A7F3D0" font-family="Inter,Segoe UI,Arial,sans-serif" font-size="25" font-weight="600" letter-spacing="3">AI  •  GENERATIVE AI  •  FULL-STACK</text>
  <text x="116" y="250" fill="#D1D5DB" font-family="Inter,Segoe UI,Arial,sans-serif" font-size="20">Learning continuously. Building practical technology.</text>
  <g transform="translate(1000 140)" fill="none" stroke="url(#accent)" stroke-width="3" opacity=".9">
    <circle r="62"/><circle r="39"/><circle r="13"/>
    <path d="M0-85V-62M0 62V85M-85 0H-62M62 0H85M-60-60L-44-44M44 44L60 60M60-60L44-44M-44 44L-60 60"/>
    <path d="M-25-25L25 25M25-25L-25 25" opacity=".55"/>
  </g>
</svg>
'''

readme = '''<div align="center">

<img src="./assets/profile-banner.svg" alt="Kishor S V — AI and Full-Stack Developer" width="100%" />

### Building useful software with AI, code, and curiosity.

[![GitHub](https://img.shields.io/badge/GitHub-kishorsv-10251E?logo=github&logoColor=white)](https://github.com/kishorsv)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kishor-sv/)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-0F766E?logo=googlechrome&logoColor=white)](https://my-portfolio-flax-five-28.vercel.app)
[![Medium](https://img.shields.io/badge/Medium-Read-111111?logo=medium&logoColor=white)](https://medium.com/@kishukishorsv123)

</div>

---

## About

I'm **Kishor S V**, a second-year **B.E. Artificial Intelligence and Machine Learning** student at **Mysore Royal Institute of Technology (MRIT)**.

I'm growing as an AI and full-stack developer by learning fundamentals, experimenting with modern tools, and building practical project prototypes.

- Exploring **Artificial Intelligence, Generative AI, and AI-powered applications**
- Building responsive web experiences and full-stack prototypes
- Practising Python, programming, and problem-solving
- Interested in technology that addresses meaningful real-world needs
- Learning through projects, collaboration, and technical challenges

> **My approach:** Learn with purpose. Build with care. Improve continuously.

## Current focus

| Area | Technologies and learning focus |
| --- | --- |
| Programming | Python, Java, JavaScript, TypeScript |
| Frontend | HTML, CSS, React |
| Backend | Node.js, Express.js, FastAPI — learning and building |
| Databases | PostgreSQL, MongoDB, Firebase |
| AI | Gemini API, AI agents, Generative AI concepts |
| Tools | Git, GitHub, VS Code |

## Selected projects

| Project | Overview | Links |
| --- | --- | --- |
| **MAUSAM** | AI-driven, hyper-local severe-weather early-warning project concept. | [Repository](https://github.com/kishorsv/MAUSAM) · [Demo](https://mausam-7kfw.vercel.app) |
| **GLOBAL_HEALTH** | Digital health platform project. | [Repository](https://github.com/kishorsv/GLOBAL_HEALTH) · [Demo](https://global-health-1.vercel.app) |
| **Health Companion AI** | AI-supported health companion project. | [Repository](https://github.com/kishorsv/Health-Companion-ai) |
| **Orbital Habitat Designer** | Interactive concept for designing orbital habitats. | [Repository](https://github.com/kishorsv/Orbital-Habitat-Designer) |
| **CivicFind India** | Government-office discovery project. | [Repository](https://github.com/kishorsv/GOVERNMENT-OFFICE-FINDER-) |

## Technology interests

<div align="center">

![Python](https://img.shields.io/badge/Python-143D2B?style=for-the-badge&logo=python&logoColor=FACC15)
![Java](https://img.shields.io/badge/Java-143D2B?style=for-the-badge&logo=openjdk&logoColor=ED8B00)
![JavaScript](https://img.shields.io/badge/JavaScript-143D2B?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![TypeScript](https://img.shields.io/badge/TypeScript-143D2B?style=for-the-badge&logo=typescript&logoColor=3178C6)
![React](https://img.shields.io/badge/React-143D2B?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-143D2B?style=for-the-badge&logo=nodedotjs&logoColor=5FA04E)
![FastAPI](https://img.shields.io/badge/FastAPI-143D2B?style=for-the-badge&logo=fastapi&logoColor=009688)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-143D2B?style=for-the-badge&logo=postgresql&logoColor=4169E1)
![MongoDB](https://img.shields.io/badge/MongoDB-143D2B?style=for-the-badge&logo=mongodb&logoColor=47A248)
![Firebase](https://img.shields.io/badge/Firebase-143D2B?style=for-the-badge&logo=firebase&logoColor=FFCA28)
![Git](https://img.shields.io/badge/Git-143D2B?style=for-the-badge&logo=git&logoColor=F05032)
![GitHub](https://img.shields.io/badge/GitHub-143D2B?style=for-the-badge&logo=github&logoColor=FFFFFF)

</div>

## GitHub analytics

These cards are optional visual extras. They are hosted by external services, so they may occasionally load slowly or become unavailable. The profile content above does not depend on them.

<div align="center">

<a href="https://github.com/kishorsv">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=kishorsv&show_icons=true&hide_border=true&bg_color=071A14&title_color=6EE7B7&icon_color=A3E635&text_color=E5F5EC&rank_icon=github" alt="Kishor's GitHub statistics" />
</a>
<a href="https://github.com/kishorsv">
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=kishorsv&layout=compact&hide_border=true&bg_color=071A14&title_color=6EE7B7&text_color=E5F5EC" alt="Most used programming languages" />
</a>

<a href="https://github.com/kishorsv">
  <img width="92%" src="https://github-readme-streak-stats.herokuapp.com/?user=kishorsv&hide_border=true&background=071A14&ring=34D399&fire=F5D76E&currStreakLabel=6EE7B7&sideLabels=E5F5EC&dates=9CA3AF" alt="GitHub contribution streak" />
</a>

</div>

## Connect

- **GitHub:** [@kishorsv](https://github.com/kishorsv)
- **LinkedIn:** [Kishor S V](https://www.linkedin.com/in/kishor-sv/)
- **Portfolio:** [my-portfolio-flax-five-28.vercel.app](https://my-portfolio-flax-five-28.vercel.app)
- **Medium:** [@kishukishorsv123](https://medium.com/@kishukishorsv123)

---

<div align="center">

### Learn • Build • Share • Repeat

*Thanks for visiting my profile.*

</div>
'''

setup = '''# Install your Emerald GitHub Profile README

## Files

- `README.md` — your GitHub profile content.
- `assets/profile-banner.svg` — the locally stored emerald banner.

## Exact setup

1. Open https://github.com/kishorsv/kishorsv
2. Open the repository's `README.md`.
3. Choose **Edit** (pencil icon).
4. Replace the existing content with the supplied `README.md`.
5. Commit the change.
6. In the same repository, create a folder named `assets` if it does not exist.
7. Inside `assets`, create a file named `profile-banner.svg`.
8. Paste the supplied SVG banner content into that file and commit.
9. Refresh https://github.com/kishorsv to view the profile.

## Important checks

- The repository name must exactly match your GitHub username: `kishorsv`.
- Keep the banner path exactly as `assets/profile-banner.svg`.
- If you rename the asset or move it, update the image path near the top of `README.md`.
- GitHub renders Markdown and SVG images, but does not support arbitrary HTML/CSS/JavaScript. This design intentionally uses simple Markdown, badges, and a self-hosted SVG.
- The stats cards are optional third-party images. If a stats service is unavailable, the rest of your profile remains readable. To remove them, delete the entire section titled `GitHub analytics`.
- No external analytics service is required for the banner or main profile content.

## Maintenance

The README and banner are files in your own repository. They will remain there until you edit or delete them. No external uptime guarantee is possible for GitHub or the optional stats providers, but the core profile has few moving parts.
'''

(assets / "profile-banner.svg").write_text(banner, encoding="utf-8")
(base / "README.md").write_text(readme, encoding="utf-8")
(base / "SETUP.md").write_text(setup, encoding="utf-8")

zip_path = Path("/mnt/data/kishorsv-emerald-profile-files.zip")
with ZipFile(zip_path, "w", ZIP_DEFLATED) as z:
    z.write(base / "README.md", "README.md")
    z.write(base / "SETUP.md", "SETUP.md")
    z.write(assets / "profile-banner.svg", "assets/profile-banner.svg")

print("Created files:")
print(base / "README.md")
print(base / "SETUP.md")
print(assets / "profile-banner.svg")
print(zip_path)
