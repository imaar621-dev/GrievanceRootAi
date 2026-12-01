# CM Helpline 181 MP — AI Root-Cause & Preventive Analytics

A software-only **AI & Analytics prototype** built for the **Madhya Pradesh CM Helpline 181 Hackathon**. Instead of merely forwarding citizen complaints to departments, this tool detects recurring geo-patterns, diagnoses the **asli jad (root cause)**, and dispatches **preventive interventions** to line department officers.

---

## Quick Start (Any OS / Any Editor)

### Prerequisites
- **Node.js 18+** (or 20+ LTS) and **npm**

### Steps to Run
1. Extract this ZIP folder and open it in any editor (**VS Code, Cursor, Antigravity, WebStorm**, etc.).
2. Open a terminal in the project root (`cm-helpline-181-ai-dashboard`) and install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```
4. Open the printed URL in your browser (default: `http://localhost:3000`).

### Production Build
```bash
npm run build
npm run preview
```

---

## Key Features Included
- **MP High-Alert Geo-Cluster Map:** Interactive hotspot visualization across Bhopal, Indore, Gwalior, Jabalpur, and Ujjain.
- **Interactive Analytics Charts:** Clickable Department Repeat Volume bars, Root-Cause Category breakdown, and Before-vs-After AI Repeat Trend curve.
- **3-Step AI Deep-Dive Panel:**
  - *Step A:* Pattern Detection (6-week trend & signal keywords)
  - *Step B:* Asli Jad / Root-Cause Intelligence (Confidence % & evidence trail)
  - *Step C:* Preventive Action Checklist (interactive tasks, custom `+ Add Task`, SLA Risk %, Monthly ₹ Savings)
- **Officer Work-Order & WhatsApp/SMS Alert Modal:** Select SLA priority (`24h / 72h / 7d`), customize Hinglish instructions, copy or dispatch the alert.
- **Live 181 AI Simulator & Batch Clustering:** Test any Hinglish/English complaint, run an 8-call batch scan, or upload a `.csv`/`.txt` complaint file.
- **CSV Report Export:** One-click export of filtered clusters and root-cause recommendations.
