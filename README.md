# OmniGuard AI

![OmniGuard AI — Customer Operations Intelligence & QA Platform](assets/banner.webp)

**Local-first QA and compliance auditing for BPO and customer-support teams.**

OmniGuard AI checks calls, chats and tickets against a company's own policy, shows the exact evidence behind every finding, and sends uncertain cases to a human reviewer. The AI runs on the customer's own machine, so recordings and transcripts never leave their network.

> This repository is a public showcase. The product source code is private and is not published here.

## The problem

QA teams in BPOs review only a small sample of calls and chats by hand. Mistakes such as a missed verification step, a refund promised without checking, or a customer's CNIC said aloud often go unseen. Cloud AI tools can help, but many companies cannot send customer recordings to an outside service.

## What OmniGuard does

![OmniGuard AI overview dashboard](assets/dashboard.webp)

<sub>Real product screenshot with demo data.</sub>

| Area | What it does |
|---|---|
| Policy to rules | Upload a policy (PDF, DOCX, TXT). OmniGuard turns it into checkable rules, with versioned drafts and an approval step. |
| Rule check templates | Ready-made checks: opening greeting, identity verification, refund handling, never asking for a password, closing. |
| Call audits | Speech-to-text on the local machine. For stereo dialer recordings, agent and customer sides can be separated (set once per dialer). |
| Chat, ticket and order audits | Audit one item at a time, or import calls, chats and order/refund cases in bulk. |
| Evidence for every finding | Each pass or fail shows the exact words it was based on. Findings cannot be edited after the fact. |
| PII masking | CNIC, phone numbers, emails, card and bank account numbers and addresses are masked before evaluation. |
| Human review | Uncertain or high-risk results go to a review queue instead of being guessed. |
| Shadow QA | Compare OmniGuard's results with your human QA team's scores to measure agreement before relying on it. |
| Reports | Agent scorecards, compliance and risk views, high-risk alerts, CSV export and print to PDF. |
| Data retention | Raw text is masked after a set period (default 90 days). Daily database backups, with restore tested. |

## How it runs

```mermaid
flowchart LR
    B[Browser] -->|HTTPS| C[Caddy<br/>HTTPS + security headers]
    C -->|/api| A[FastAPI backend]
    C --> W[React web app]
    A --> D[(PostgreSQL)]
    A --> Q[Job queue]
    Q --> K[Worker]
    A --> L[Local AI<br/>Ollama LLM + faster-whisper]
    K --> L
```

Everything above runs inside the customer's environment. There is no call to an outside AI API.

## Technology

| Layer | Stack |
|---|---|
| Web app | React, TypeScript, Vite, TanStack Query, Tailwind CSS |
| Backend | Python, FastAPI, Pydantic, SQLAlchemy, Alembic |
| Database | PostgreSQL |
| Local AI | Ollama (open-weight LLM), faster-whisper |
| Serving | Caddy (HTTPS, security headers) |
| Security | HttpOnly session cookie, CSRF header check, role-based access, sessions end on password change, least-privilege database login |

## Engineering checks

- 208 automated backend tests and 27 web tests passing.
- Secret scan (gitleaks): no secrets in code.
- Load test: 100 concurrent connections for 10 seconds on the web app and session API with 0 errors.
- Lighthouse (landing page, mobile, slow network): Performance 91–95.

These checks cover the engineering. Accuracy on real BPO data has not been measured yet: that is what the pilot below is for.

## Status

Working product, ready for a first pilot. Looking for one BPO or support team to run a Shadow QA pilot: OmniGuard audits the same interactions as your QA team, and we measure how often the two agree.

## Contact

For a demo or a pilot, message me on LinkedIn: **[linkedin.com/in/ehsan-ali-shah](https://www.linkedin.com/in/ehsan-ali-shah)**

## License

Copyright (c) 2026 OmniGuard AI. All rights reserved. See [LICENSE](LICENSE).
