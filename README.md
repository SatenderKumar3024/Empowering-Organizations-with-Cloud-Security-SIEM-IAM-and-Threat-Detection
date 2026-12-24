<div align="center">

# Cybersecurity Incident Response Platform

**Interactive incident response playbooks, compliance mapping and a simulated security operations dashboard, all in the browser.**

[![Live demo](https://img.shields.io/badge/demo-live-brightgreen?logo=vercel)](https://v0-cybersecurity-incident-response.vercel.app/)
[![Status: demo](https://img.shields.io/badge/status-portfolio%20demo-orange)](#known-limitations)
[![Version 0.1.0](https://img.shields.io/badge/version-0.1.0-blue)](package.json)
[![Next.js 15](https://img.shields.io/badge/Next.js-15-black?logo=nextdotjs)](https://nextjs.org/)
[![React 19](https://img.shields.io/badge/React-19-149eca?logo=react&logoColor=white)](https://react.dev/)
[![TypeScript 5](https://img.shields.io/badge/TypeScript-5-3178c6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![License: all rights reserved](https://img.shields.io/badge/license-all%20rights%20reserved-lightgrey)](#license)

[Live demo](https://v0-cybersecurity-incident-response.vercel.app/) · [Quick start](#quick-start) · [How it works](#how-it-works) · [Architecture](docs/architecture.md) · [Known issues](docs/known-issues.md)

<img src="docs/images/home.png" alt="Home page with the headline Empowering Organizations with Cloud Security, SIEM, IAM, and Threat Detection" width="850">

</div>

> [!IMPORTANT]
> This is a **demonstration project**. All threats, alerts, tickets and scan results are sample data. It does not connect to Splunk, ServiceNow or any other live system, and it should not be used to monitor a real environment.

<details>
<summary><strong>Table of contents</strong></summary>

- [What is this?](#what-is-this)
- [Why use it?](#why-use-it)
- [Preview](#preview)
- [Key features](#key-features)
- [How it works](#how-it-works)
- [Project structure](#project-structure)
- [Tech stack and requirements](#tech-stack-and-requirements)
- [Quick start](#quick-start)
- [Usage examples](#usage-examples)
- [Configuration](#configuration)
- [Known limitations](#known-limitations)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

</details>

## What is this?

A web application that shows how a security team can organize its response to an incident. It brings together:

- **Playbooks**: what to do, step by step, during a DDoS attack, an insider threat or a cloud breach.
- **Compliance mapping**: which NIST and ISO controls those steps relate to.
- **A sample operations dashboard**: what SIEM alerts, threat indicators and incident tickets look like side by side.

It runs entirely in the browser. There is no backend, database or API key to set up.

## Why use it?

| If you are a... | You can use it to... |
|:--|:--|
| **Student or career changer** | Learn the phases of incident response and see how they map to real controls |
| **Security analyst** | Download playbooks as PDFs and adapt them to your own team |
| **GRC practitioner** | See how response steps relate to NIST CSF, NIST SP 800-53 and ISO 27001 |
| **Developer** | Study or extend a Next.js security dashboard interface |
| **Recruiter or hiring manager** | Explore the author's security and front-end work in the [live demo](https://v0-cybersecurity-incident-response.vercel.app/) |

## Preview

Every image below is a screenshot of this project running locally, or a file it generated.

| Indicators of compromise | Incident tickets (sample data) |
|:--:|:--:|
| <img src="docs/images/dashboard-iocs.png" alt="Dashboard table of sample indicators of compromise" width="420"> | <img src="docs/images/dashboard-servicenow.png" alt="Dashboard table of sample ServiceNow incidents" width="420"> |
| **DDoS playbook** | **The same playbook as a PDF** |
| <img src="docs/images/playbook-ddos.png" alt="Expanded DDoS playbook with NIST CSF control labels" width="420"> | <img src="docs/images/playbook-pdf.png" alt="First page of the generated DDoS playbook PDF" width="260"> |

## Key features

| Feature | What it does | Data |
|:--|:--|:--|
| **Incident response playbooks** | Three playbooks with five phases each, and NIST CSF control labels on every phase | Written content |
| **GRC framework mapping** | Tables covering 12 NIST CSF, 9 ISO 27001 and 9 NIST SP 800-53 controls | Written content |
| **Security research** | Summaries of NIST SP 800-53, ISO 27001, MITRE ATT&CK and GRC practice | Written content |
| **PDF generation** | Builds playbook, research and combined report PDFs in the browser | Generated |
| **Indicators of compromise (IOC) table** | Searchable table with CSV export | Sample |
| **Splunk and ServiceNow views** | Mock SIEM and ticketing screens | Sample |
| **Vulnerability scanner** | Plays a scan animation, then lists invented findings | Simulated |
| **Threat updates** | Adds new example threats on a timer | Simulated |
| **Security assistant** | Answers questions on 9 topics by keyword matching. It does not use an AI model | Built-in text |

**Where does IAM fit?** Identity and access management appears as guidance: least privilege, credential rotation and MFA steps in the playbooks, plus access controls such as `PR.AC-4`, `AC-2` and `A.9.2.3` in the mapping tables. There is no separate IAM module.

## How it works

The visitor explores the content, the browser runs all the logic, and the results are shown on screen or saved as a file.

```mermaid
flowchart TD
    V([Visitor]) --> H["Home page<br/>app/page.tsx"]

    H --> P["Playbooks and<br/>GRC mapping"]
    H --> D["Threat dashboard"]
    H --> A["Security assistant"]

    C[("Written content<br/>in components")] --> P
    S[("Sample data and<br/>timers")] --> D
    K[("Keyword answers")] --> A

    P --> G["PDF generator<br/>lib/pdf-generator.ts"]
    G --> F([PDF download])
    D --> X([CSV download])
    A --> R([Reply on screen])
```

Each playbook follows the same path from detection to lessons learned. The phase names below are from the DDoS playbook:

```mermaid
flowchart LR
    A["Detection<br/>and analysis"] --> B[Containment]
    B --> C[Eradication]
    C --> D[Recovery]
    D --> E[Post-incident]
    E -. "improve" .-> A
```

For routes, the sign-in flow and a component map, see [docs/architecture.md](docs/architecture.md).

## Project structure

```text
.
├── app/                          Pages (Next.js App Router)
│   ├── page.tsx                  Home page: assembles every section
│   ├── layout.tsx                Shared shell: theme, demo sign-in, notifications
│   ├── globals.css               Active global styles and color variables
│   ├── auth/login, auth/register Demo sign-in and sign-up pages
│   └── dashboard/                Signed-in dashboard, and a component test page
├── components/
│   ├── playbooks-section.tsx     Playbook content (edit playbooks here)
│   ├── grc-section.tsx           Compliance control tables
│   ├── research-section.tsx      Framework summaries
│   ├── dashboard-section.tsx     Dashboard shown on the home page
│   ├── downloads-section.tsx     Report builder and quick downloads
│   ├── ai-security-assistant.tsx Keyword-based assistant
│   ├── auth/                     Demo sign-in logic
│   ├── dashboard/                Layout and tabs for /dashboard
│   ├── integration/              Splunk, ServiceNow and integration cards
│   └── ui/                       Reusable shadcn/ui building blocks
├── hooks/                        Toast and mobile-screen hooks
├── lib/
│   ├── pdf-generator.ts          Creates PDF files with jsPDF
│   ├── websocket-service.ts      Simulated live event feed
│   └── utils.ts                  CSS class helper
├── public/                       Images and logos
├── docs/                         Architecture, known issues and screenshots
├── next.config.mjs               Next.js build settings
├── tailwind.config.ts            Design tokens and Tailwind setup
└── pnpm-lock.yaml                Exact dependency versions
```

## Tech stack and requirements

| Area | Technology |
|:--|:--|
| Framework | Next.js 15 (App Router), React 19, TypeScript 5 |
| Styling | Tailwind CSS 3.4, shadcn/ui, Radix UI, Lucide icons |
| Motion and 3D | Framer Motion, Three.js, React Three Fiber |
| Charts and files | Recharts, jsPDF |
| Hosting | Vercel (live demo) |

**You need:**

- [Node.js](https://nodejs.org/) 20 or later. Tested with 22.24.
- [pnpm](https://pnpm.io/installation) 9 or later. Tested with 10.28.
- Internet access when building, because the Inter font is fetched from Google Fonts.

Use pnpm rather than npm or Yarn. Several dependencies are set to `latest`, and only `pnpm-lock.yaml` pins them to versions known to work together.

## Quick start

1. **Clone the repository**

   ```bash
   git clone https://github.com/SatenderKumar3024/Empowering-Organizations-with-Cloud-Security-SIEM-IAM-and-Threat-Detection.git incident-response-platform
   cd incident-response-platform
   ```

2. **Install dependencies**

   ```bash
   pnpm install --frozen-lockfile
   ```

3. **Start the app**

   ```bash
   pnpm dev
   ```

4. **Open <http://localhost:3000>**

To run a production build instead:

```bash
pnpm build
pnpm start
```

## Usage examples

| Task | What to do | What you get |
|:--|:--|:--|
| **Download a playbook** | Open **Security**, expand *DDoS Attack Response*, select **Download Playbook** | `ddos-attack-playbook.pdf` |
| **Build a combined report** | Go to **Documentation & Downloads**, enter an organization name, choose sections, select **Download Comprehensive Report** | `comprehensive-cybersecurity-report.pdf` |
| **Export indicators** | Open **Dashboard**, stay on the **IOCs** tab, select **Export** | `iocs_export.csv` |
| **Ask the assistant** | Type `What is a SIEM?` in the assistant panel | A short definition of SIEM |

<details>
<summary><strong>Sample CSV output</strong></summary>

```csv
Type,Value,First Seen,Last Seen,Confidence,Source,Campaign
IP Address,"192.168.45.123",2025-04-20,2025-04-27,High,Internal SIEM,BlackCat Ransomware
Domain,"malicious-domain.com",2025-04-22,2025-04-27,Medium,Threat Intelligence Feed,N/A
```

</details>

<details>
<summary><strong>Sample assistant reply</strong></summary>

<img src="docs/images/assistant.png" alt="The assistant answering the question What is a SIEM" width="700">

</details>

## Configuration

No environment variables are needed. These settings live in the code:

| Setting | File | Current value |
|:--|:--|:--|
| Default theme | `app/layout.tsx` | `dark` |
| Page title and description | `app/layout.tsx` | See `metadata` |
| Playbook content | `components/playbooks-section.tsx` | 3 playbooks |
| Assistant answers | `components/ai-security-assistant.tsx` | 9 topics |
| Threat update interval | `components/real-time-updates.tsx` | 30 seconds |
| Pop-up threat interval | `components/threat-notification.tsx` | 15 seconds |
| Build checks | `next.config.mjs` | Lint and type errors do not stop a build |

## Known limitations

- **The signed-in dashboard (`/dashboard`) and the Threat Map tab currently crash.** The other dashboard tabs on the home page open normally.
- **Sign-in is for demonstration only.** It runs in the browser and protects nothing. Do not enter a real password.
- **The contact form does not send messages.** Use the [contact details](#contact) below.
- **Some download buttons only show a message.** Playbook, combined report and detailed research PDFs do work.
- **Some dependencies have published security advisories.** Update them before you deploy your own copy.

Causes, affected files and suggested fixes are in [docs/known-issues.md](docs/known-issues.md).

## Roadmap

Planned by the author. None of these is available yet:

- AI-powered threat analysis
- CrowdStrike, Tenable and Elastic integrations
- More detailed NIST CSF and ISO 27001 control mapping

## Contributing

Suggestions and fixes are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md), or [open an issue](https://github.com/SatenderKumar3024/Empowering-Organizations-with-Cloud-Security-SIEM-IAM-and-Threat-Detection/issues).

## License

© 2025 Satender Kumar. All rights reserved. No open-source license has been granted, so please ask before reusing the code or content.

Splunk, ServiceNow and other product names belong to their owners. This project is not affiliated with or endorsed by them.

## Contact

**Satender Kumar**

- Email: [satenderkumar.analyst@gmail.com](mailto:satenderkumar.analyst@gmail.com)
- LinkedIn: [satender-kumar3024](https://linkedin.com/in/satender-kumar3024)
- Schedule a call: [Calendly](https://calendly.com/satenderkumar-analyst)
