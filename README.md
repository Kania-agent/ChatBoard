# 💬 ChatBoard

> Discussion Forum — AI-generated full-stack web application

Community forum with threaded discussions, upvote system, category tags, user profiles, and trending topics.

**Built by [MiMo](https://100t.xiaomimimo.com/)** 🤖

---

## 📸 Screenshots

### Dashboard View
![ChatBoard Dashboard](screenshots/project_ChatBoard_dashboard.png)

### Full Page
![ChatBoard Full Page](screenshots/project_ChatBoard_full.png)

---

## ✨ Features

- Thread discussions
- Upvote/downvote
- Category tags
- User profiles
- Trending topics
- Notification bell

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────┐
│                  ChatBoard Frontend                  │
├─────────────────────────────────────────────────┤
│  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │
│  │ index.html│  │ style.css │  │  script.js   │  │
│  │  (Layout) │  │ (Styling) │  │ (Logic+Data) │  │
│  └──────────┘  └──────────┘  └──────────────┘  │
│        │              │              │           │
│        └──────────────┼──────────────┘           │
│                       │                          │
│              ┌────────▼────────┐                 │
│              │   DOM Rendering  │                 │
│              │   Event Handlers │                 │
│              │   Chart Canvas   │                 │
│              └─────────────────┘                 │
└─────────────────────────────────────────────────┘
```

---

## 🚀 Quick Start

```bash
git clone https://github.com/Kania-agent/ChatBoard.git
cd ChatBoard
npm install
npm start
```

---

## 🛠️ Tech Stack

- **HTML5** — Semantic markup
- **CSS3** — Flexbox + Grid layout, responsive design
- **JavaScript** (ES6+) — DOM manipulation, Canvas API
- **Canvas API** — Data visualization charts

---

## 📄 License

MIT © Kania-agent

---

*This project was built as part of the [MiMo](https://100t.xiaomimimo.com/) developer grant program.*
