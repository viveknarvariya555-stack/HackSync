# HackSync

> **Centralized Hackathon Ecosystem, Smart Teammate Matcher & AI-Moderated Collaboration Platform**

![Status](https://img.shields.io/badge/Status-Planning%20%2F%20MVP-blue)
![Stack](https://img.shields.io/badge/Stack-MERN%20%7C%20Socket.io%20%7C%20AI-green)
![Degree](https://img.shields.io/badge/LNCT%20Bhopal-B.Tech%20CSE-orange)

## Overview
**HackSync** is an all-in-one web platform designed to streamline the complete student hackathon lifecycle—from event discovery and skill-based teammate matching to real-time collaboration, peer learning, and achievement celebration.

- **Authors:** Vivek Kumar Narvariya
- **Institution:** Lakshmi Narain College of Technology (LNCT), Bhopal
- **Degree:** B.Tech in Computer Science and Engineering
- **Domain:** Full-Stack Web Development, Real-Time Systems, and Artificial Intelligence

---

## Problem Statement
Students participating in national (e.g., SIH), inter-college, and corporate hackathons face four key challenges:
1. **Scattered Information:** Deadlines and event details are spread across Devpost, Unstop, MLH, LinkedIn, and college portals.
2. **Inefficient Team Formation:** Random networking often creates unbalanced teams (missing frontend, backend, AI/ML, or UI/UX skills) that abandon projects.
3. **Fragmented Collaboration:** Switching between Google Docs, Canva/PPT, and manual GitHub links wastes time under tight deadlines.
4. **Low-Signal Communities:** Open peer platforms are cluttered with spam, memes, and off-topic posts.

---

## Key Modules & Features

1. **Centralized Hackathon Aggregator**
   - Daily curated inter-college, national, and corporate hackathons.
   - Smart bookmarking with automated deadline alerts.
   - Filtering by tech stack, prize pool, team size, and deadline.

2. **Skill-Based & Complementary Teammate Matcher**
   - Matches users to teams based on missing skill gaps.
   - Live GitHub profile sync (repos, contribution stats, activity graphs).
   - Team invites, request-to-join, and applicant filtering dashboards.

3. **Real-Time Team Workspace**
   - Simultaneous collaborative presentation (PPT) canvas and slide editor.
   - Direct Figma and cloud asset embeds.
   - Direct GitHub repo linkage with live commit stream and activity ticker.

4. **Project Build Logs & Peer Tutorials Hub**
   - Step-by-step developer journals with architecture, code snippets, and bug fixes.
   - **"Fork/Clone Idea"** feature for junior students.
   - Peer Q&A and technical comment threads.

5. **AI-Moderated Mini Vlogs & Achievement Wall**
   - 30–60 second behind-the-scenes hackathon video logs.
   - **AI Content Guardian:** Pre-upload Vision/LLM validation blocking non-study, non-coding, or non-hackathon content.
   - Dynamic achievement badges and hall of fame boards.

---

## Tech Stack

| Layer | Technology / Tool | Purpose |
|---|---|---|
| **Frontend** | React.js / Next.js, Tailwind CSS, Lucide React | Responsive UI and component-based design |
| **Backend** | Node.js, Express.js | REST APIs, business logic, authentication |
| **Real-Time Layer** | Socket.io | Live workspace collaboration & activity feeds |
| **Database** | MongoDB (NoSQL) | Workspaces, team data, and project logs |
| **AI Moderation** | Google Gemini API / OpenAI API (GPT-4o mini) | Text & video-frame academic moderation |
| **Integrations** | Octokit (GitHub REST SDK), Cloudinary / AWS S3 | Live commit history & media storage |

---

## MVP Scope & Risk Mitigation
- **Core MVP:** Centralized Hackathon Discovery + Skill-Based Teammate Matcher with GitHub Sync and invite/join workflow.
- **Key Risk:** External Vision/LLM API rate limits, latency, and cost during video moderation.
- **Backup Plan:** Extract 3–5 keyframes + text metadata instead of raw video, with a keyword fallback and `"Pending Review"` queue when API quotas are reached.

---

## Documentation
- `docs/HackSync-Proposal.pdf` — Project Proposal & Specification Document

---

## Planned Repository Structure
```text
HackSync/
├── client/          # React.js / Next.js frontend
├── server/          # Node.js / Express.js + Socket.io backend
├── docs/            # Proposal PDF, diagrams, and rubric notes
└── README.md        # Project overview and documentation
```

## Planned Setup (Development)
```bash
git clone https://github.com/viveknarvariya555-stack/HackSync.git
cd HackSync
# Frontend and backend setup commands will be added once scaffolding is pushed.
```

## License
Academic / Educational Project — LNCT Bhopal.
