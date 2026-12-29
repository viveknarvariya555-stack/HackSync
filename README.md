# HackSync

> **Centralized Hackathon Ecosystem, Smart Teammate Matcher & AI-Moderated Collaboration Platform**

![Status](https://img.shields.io/badge/Status-Planning%20%2F%20MVP-blue)
![Stack](https://img.shields.io/badge/Stack-MERN%20%7C%20Socket.io%20%7C%20AI-green)
![Institution](https://img.shields.io/badge/LNCT%20Bhopal-B.Tech%20CSE-orange)

## Overview
**HackSync** is an all-in-one web platform designed to streamline the complete student hackathon lifecycle—from event discovery and skill-based teammate matching to real-time collaboration, peer learning, and achievement celebration.

- **Author:** Vivek Kumar Narvariya
- **Institution:** Lakshmi Narain College of Technology (LNCT), Bhopal
- **Degree:** B.Tech in Computer Science and Engineering
- **Category:** Minor Project (TNP Rubric 2k28)
- **Domain:** Full-Stack Web Development (MERN), Real-Time Systems, and Artificial Intelligence
- **Repository:** [github.com/viveknarvariya555-stack/HackSync](https://github.com/viveknarvariya555-stack/HackSync)

---

## Problem Statement
Students participating in national (e.g., SIH), inter-college, and corporate hackathons face four key challenges:
1. **Scattered Information:** Deadlines and event details are spread across Devpost, Unstop, MLH, LinkedIn, and college portals.
2. **Inefficient Team Formation:** Random networking creates unbalanced teams (missing frontend, backend, AI/ML, or UI/UX skills) that often abandon projects.
3. **Fragmented Collaboration:** Switching between Google Docs, Canva/PPT, Figma, and manual GitHub links wastes time under tight deadlines.
4. **Low-Signal Communities:** Open peer platforms are cluttered with spam, memes, and off-topic posts.

---

## Key Modules & Features

1. **Centralized Hackathon Aggregator**
   - Daily curated inter-college, national, and corporate hackathons.
   - Smart bookmarking with automated deadline alerts.
   - Filtering by tech stack, prize pool, team size limits, and deadlines.

2. **Skill-Based & Complementary Teammate Matcher**
   - Matches users to teams based on missing skill gaps.
   - Live GitHub profile sync via Octokit (repos, contribution stats, activity graphs).
   - Team invitations, request-to-join, and applicant filtering dashboards.

3. **Real-Time Team Workspace**
   - Simultaneous collaborative presentation (PPT) canvas and slide editor powered by Socket.io.
   - Direct Figma and cloud asset embeds.
   - Direct GitHub repo linkage with live commit stream and activity ticker.

4. **Project Build Logs & Peer Tutorials Hub**
   - Step-by-step developer journals with architecture, code snippets, and bug fixes.
   - **"Fork / Clone Idea"** feature for junior students.
   - Peer Q&A and technical comment threads.

5. **AI-Moderated Mini Vlogs & Achievement Wall**
   - 30–60 second behind-the-scenes hackathon video logs.
   - **AI Content Guardian:** Pre-upload Vision/LLM validation blocking non-study, non-coding, or non-hackathon content.
   - Dynamic achievement badges and Hall of Fame boards.

---

## Tech Stack

| Layer | Technology / Tool | Purpose |
|---|---|---|
| **Frontend** | React.js / Next.js, Tailwind CSS, Lucide React | Responsive UI and component-based design |
| **Backend** | Node.js, Express.js | REST APIs, business logic, authentication |
| **Real-Time Layer** | Socket.io | Live workspace collaboration & activity feeds |
| **Database** | MongoDB (NoSQL) | Workspaces, team data, and project logs |
| **AI Content Guardian** | Google Gemini API / OpenAI API (GPT-4o mini) | Text & video-frame academic moderation |
| **External Integrations** | Octokit (GitHub REST SDK), Cloudinary / AWS S3 | Live commit history & media storage |

---

## MVP Scope & Risk Mitigation
- **Core MVP:** Centralized Hackathon Discovery + Skill-Based Teammate Matcher with GitHub Sync and end-to-end invite/join workflow.
- **Estimated Hosting Cost (MVP/Demo):** ₹0/month (Vercel, Render/Railway, MongoDB Atlas M0, Cloudinary free tier, Gemini API free tier).
- **Key Risk:** External Vision/LLM API rate limits, latency, and cost during video moderation.
- **Backup Plan:** Sample 3–5 keyframes + text metadata instead of raw video; fall back to keyword checks + `"Pending Review"` queue when API quotas are reached.

---

## Documentation
- [HackSync Project Proposal (PDF)](./docs/HackSync-Proposal.pdf) — Complete Minor Project Proposal & Specification Document
- [Docs Index](./docs/README.md)

---

## Planned Repository Structure
```text
HackSync/
├── client/          # React.js / Next.js frontend
├── server/          # Node.js / Express.js + Socket.io backend
├── docs/            # Proposal PDF, diagrams, and documentation
│   ├── HackSync-Proposal.pdf
│   └── README.md
└── README.md        # Project overview and specification
```

## Planned Setup (Development)
```bash
git clone https://github.com/viveknarvariya555-stack/HackSync.git
cd HackSync
# Frontend and backend setup commands will be added once scaffolding is pushed.
```

## License
Academic / Educational Project — LNCT Bhopal.
