# Employee ID Lifecycle Automation (n8n + Vanilla JS)

An end-to-end internal operations workflow that automates **Employee ID card requests** (*New*, *Renewal*, and *Lost-Replace*) with two-tier validation, dynamic SLA assignment, and multi-level human-in-the-loop approvals.

## Architecture Overview

```text
[ Frontend Portal (index.html) ]
       │  1. Real-time regex validation (EMP12345 or 12345)
       ▼  HTTP POST (JSON)
[ n8n Webhook Trigger ]
       │
       ▼
[ Code Node (Backend Gatekeeper) ]
       │  2. Re-validates payload, normalizes IDs, assigns SLA & routing path
       ├──► Invalid (400 Bad Request) ──► Respond to Webhook (Error JSON)
       │
       ▼ Valid (200 OK)
[ Respond to Webhook ] ──► Returns Ticket ID (EID-XXXXXX) to UI
       │
       ▼
[ Wait Node: Manager Approval ] ──► Signed GET Webhook Link (?decision=approved/rejected)
       │
       ├──► Rejected ──► Final Status: Rejected by Manager
       │
       ▼ Approved
[ Conditional Router: Lost-Replace? ]
       ├──► False (New / Renewal) ──► Final Status: Approved by Manager (Badge Printing)
       └──► True (Lost-Replace)   ──► [ Wait Node: Physical Security Sign-Off ] ──► Final Status: Dual Approved
```

## Key Engineering Highlights
- **Two-Layer Validation:** Frontend JavaScript blocks malformed Employee IDs (`e@2012`) before network submission, while the n8n backend `Code` node acts as an API gatekeeper returning structured HTTP `200`/`400` responses.
- **Conditional Multi-Tier Approvals:** Automatically routes *New* and *Renewal* requests through a single Manager approval (24–48h SLA), while escalating *Lost-Replace* requests to require both **Manager + Physical Security** sign-off (12h priority SLA).
- **Stateless Webhook Resume Loops:** Uses signed `GET` resume URLs (`$execution.resumeUrl`) so approvers can approve or reject directly via one-click links without needing complex portal logins.

## Project Structure
```text
employee-id-automation/
├── index.html                          # Frontend intake portal with live validation
├── workflow/
│   └── employee-id-lifecycle.json      # Exportable n8n workflow definition
├── screenshots/
│   ├── workflow-canvas.png             # Full n8n node architecture
│   └── frontend-portal.png             # Live UI submission confirmation
└── README.md
```

## How to Run Locally
1. Start n8n locally:
   ```bash
   npx n8n
   ```
2. Open `http://localhost:5678`, create a new workflow, and import `workflow/employee-id-lifecycle.json`.
3. Activate the workflow (toggle **Active** in the top-right corner).
4. Serve the frontend portal:
   ```bash
   npx serve -l 3000
   ```
5. Open `http://localhost:3000` and submit a test request (`EMP12234` or `12234`).
