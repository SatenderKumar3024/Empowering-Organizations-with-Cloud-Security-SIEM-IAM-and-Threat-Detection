# Architecture

How the application is put together, for anyone who wants to change or extend it. For an overview, start with the [README](../README.md).

## At a glance

- One Next.js application using the App Router. Every page is prerendered as static content.
- All logic runs in the browser. There are no API routes, server actions, middleware or database.
- Content and sample data are written directly in the component files.
- The only stored data is the demo user, kept in the browser's `localStorage`.

## System overview

```mermaid
flowchart TB
    subgraph Browser
        L["app/layout.tsx"] --> T["ThemeProvider"]
        T --> AP["AuthProvider"]
        AP --> R["Pages"]
        R --> CS["Section components"]
        CS --> UI["components/ui"]
        CS --> PDF["lib/pdf-generator.ts"]
        CS --> WS["lib/websocket-service.ts<br/>simulated feed"]
        AP <--> LS[("localStorage<br/>cybersec-user")]
    end
    Host["Static hosting"] --> L
    PDF --> DL([File download])
```

## Routes

| Route | File | Purpose | Status |
|:--|:--|:--|:--|
| `/` | `app/page.tsx` | Public home page with all sections | Works, except the Threat Map tab |
| `/auth/login` | `app/auth/login/page.tsx` | Demo sign-in | Works |
| `/auth/register` | `app/auth/register/page.tsx` | Demo sign-up | Works |
| `/dashboard` | `app/dashboard/page.tsx` | Dashboard for signed-in users | Crashes after sign-in ([details](known-issues.md#1-the-signed-in-dashboard-crashes)) |
| `/dashboard/test` | `app/dashboard/test/page.tsx` | Page for trying out components by hand | Opens; does not run automated tests |

## Home page sections

`app/page.tsx` shows these from top to bottom:

| Order | Component | Section |
|--:|:--|:--|
| 1 | `navbar.tsx`, `hero-section.tsx` | Navigation and introduction |
| 2 | `about-section.tsx` | About this project |
| 3 | `dashboard-section.tsx` | Threat intelligence dashboard |
| 4 | `real-time-updates.tsx` | Simulated threat updates |
| 5 | `research-section.tsx` | Security research |
| 6 | `playbooks-section.tsx` | Playbooks and NIST CSF details |
| 7 | `grc-section.tsx` | GRC framework mapping |
| 8 | `integration/integration-tools.tsx` | Integration cards |
| 9 | `downloads-section.tsx` | Report builder and downloads |
| 10 | `contact-section.tsx`, `footer.tsx` | Contact details and footer |
| Floating | `threat-notification.tsx`, `ai-security-assistant.tsx` | Threat pop-up and assistant |

## Demo sign-in flow

This flow shows the interface only. It is not a security control, because anyone can edit `localStorage`.

```mermaid
sequenceDiagram
    actor U as Visitor
    participant P as Login page
    participant A as AuthProvider
    participant S as localStorage
    participant D as Dashboard page

    U->>P: Enter email and password
    P->>A: login(email, password)
    A->>A: Compare with the demo account
    alt Details match
        A->>S: Save the demo user
        P->>D: Open /dashboard
        D->>A: Check isAuthenticated
    else Details do not match
        A-->>P: Show "Invalid credentials"
    end
```

The demo account is shown on the login page. Sign-up accepts any matching pair of passwords. The password is not saved.

## Creating a PDF

```mermaid
sequenceDiagram
    actor U as Visitor
    participant C as Playbook card
    participant G as pdf-generator.ts
    participant B as Browser

    U->>C: Select Download Playbook
    C->>G: generatePlaybookPDF(title, steps, controls)
    G->>G: Lay out pages with jsPDF
    G-->>C: PDF file data
    C->>B: downloadPDF(file, name)
    B-->>U: Save the PDF
```

| Function | Used by | Result |
|:--|:--|:--|
| `generatePlaybookPDF` | `playbook-card.tsx` | One playbook with its NIST CSF controls |
| `generateResearchPDF` | `research-details.tsx` | One framework summary |
| `generateComprehensiveReport` | `comprehensive-report.tsx` | A report of the chosen sections |
| `generateCompliancePDF` | Nothing yet | A table of controls |

## Where the data comes from

| Data | Source | Changes over time? |
|:--|:--|:--|
| Playbooks, controls, research | Constants in components | No |
| IOCs, tickets, alerts, team | Constants in components | No |
| Scan results | Random values in `vulnerability-scanner.tsx` | On each scan |
| Threat updates | Random values in `real-time-updates.tsx` | Checked every 30 seconds |
| Pop-up threats | Random values in `threat-notification.tsx` | Every 15 seconds |
| `/dashboard` Splunk feed | `initializeWebSocketDemo()` in `lib/websocket-service.ts` | Every 10 seconds |

`websocket-service.ts` contains a `connect(url)` method for a real WebSocket server, but nothing calls it.

## Common changes

| Goal | Where to start |
|:--|:--|
| Edit or add a playbook | Copy a playbook object in `playbooks-section.tsx`, then add a matching `<PlaybookCard>` |
| Add a control | Add an entry to `frameworks` in `grc-section.tsx` |
| Teach the assistant a topic | Add a keyword and answer to `knowledgeBase` in `ai-security-assistant.tsx` |
| Change colors | Edit the CSS variables in `app/globals.css` |
| Add a page | Create `app/<name>/page.tsx` |
