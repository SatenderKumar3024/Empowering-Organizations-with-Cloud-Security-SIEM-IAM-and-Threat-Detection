# Known issues

Problems found by building the project, running it and testing it in Chromium on 24 December 2026 (Node.js 22.24, pnpm 10.28). None has been fixed yet. Only the suggested fix for issue 1 has been tested.

| # | Issue | Impact | Area |
|--:|:--|:--|:--|
| 1 | [The signed-in dashboard crashes](#1-the-signed-in-dashboard-crashes) | High | `/dashboard` |
| 2 | [The Threat Map tab crashes the page](#2-the-threat-map-tab-crashes-the-page) | High | Home page |
| 3 | [Dependencies need security updates](#3-dependencies-need-security-updates) | High | `package.json` |
| 4 | [On-page security claims are not implemented](#4-on-page-security-claims-are-not-implemented) | High | Contact form, footer |
| 5 | [Some buttons report success without doing anything](#5-some-buttons-report-success-without-doing-anything) | Medium | Contact, downloads |
| 6 | [Sidebar and integration buttons do not change tabs](#6-sidebar-and-integration-buttons-do-not-change-tabs) | Medium | Home page dashboard |
| 7 | [Framework references need review](#7-framework-references-need-review) | Medium | Playbooks, footer |
| 8 | [Smaller issues](#8-smaller-issues) | Low | Various |

## 1. The signed-in dashboard crashes

After sign-in, `/dashboard` shows "Application error". `components/ui/sidebar.tsx` imports `useIsMobile` from `@/hooks/use-mobile`, but that file exports `useMobile`. The build prints this as a warning and continues.

**Suggested fix:** import `useIsMobile` from `@/components/ui/use-mobile`, which does export it. With this one-line change in a test copy, the dashboard opened without errors.

## 2. The Threat Map tab crashes the page

`components/three-d-globe.tsx` loads two files that are not in `public/`:

- `/assets/3d/texture_earth.jpg`
- `/fonts/Inter_Bold.json`

**Suggested fix:** add both files, or remove the texture and custom font from the globe.

## 3. Dependencies need security updates

`pnpm audit --prod` reports critical advisories, including for the pinned versions of Next.js and jsPDF. Some of the other findings come from `expo` and `react-native` packages, which the source code never imports.

**Suggested fix:** upgrade Next.js and jsPDF to patched releases, remove unused packages, then run `pnpm audit --prod` again. Replace `latest` in `package.json` with fixed version ranges.

## 4. On-page security claims are not implemented

The contact form and footer say the site uses reCAPTCHA, Content Security Policy headers and input sanitization, and the form names DOMPurify. None of these is in the source code. Form fields use only the browser's built-in validation. HTTPS on the live site is provided by Vercel.

**Suggested fix:** implement these protections or remove the wording.

## 5. Some buttons report success without doing anything

| Button | Message shown | What happens |
|:--|:--|:--|
| Contact form | "Message Sent" | Nothing is sent |
| Quick Downloads tab | "Download Complete" | No file is created |
| GRC **Download Framework** | "PDF Generated" | No file is created |
| Lower **Download Research** button | "PDF Generated" | No file is created |

**Suggested fix:** connect the download buttons to `lib/pdf-generator.ts`, and send the form to an email service or change it to a `mailto:` link.

## 6. Sidebar and integration buttons do not change tabs

On the home page, the dashboard sidebar and the **View Dashboard** buttons do not switch tabs. Use the tabs above the panel instead. The code calls `.click()` on the tab, but Radix UI tabs respond to mouse-down and keyboard events. The home page dashboard also does not listen for the sidebar's `dashboardNavigate` event.

**Suggested fix:** listen for `dashboardNavigate` in `dashboard-section.tsx`, as `dashboard-content.tsx` already does.

## 7. Framework references need review

- The DDoS playbook lists `RC.MI-1` and `RC.MI-2`. These are not NIST CSF subcategories. `RC.IM-1` and `RC.IM-2` may be what was intended.
- The control IDs follow NIST CSF 1.1 and ISO 27001:2013. Newer editions of both exist: CSF 2.0 and ISO 27001:2022.
- The footer links to NIST SP 800-61 Revision 2, which NIST [withdrew on 3 April 2025](https://csrc.nist.gov/pubs/sp/800/61/r2/final) and replaced with Revision 3.

## 8. Smaller issues

- **Missing pages:** `/auth/forgot-password`, `/privacy-policy` and `/terms-of-service` are linked but return 404.
- **Hard-to-see charts:** bars in the home page Splunk view are drawn in black on a dark background.
- **Impossible scores:** simulated CVSS scores can be higher than 10, which is the maximum.
- **PDF page numbers:** a two-page playbook is labeled "Page 1 of 1".
- **Type checks:** `tsc --noEmit` reports 17 errors, which `next.config.mjs` tells the build to ignore.
- **Linting:** ESLint is not configured, so `pnpm lint` opens a setup prompt.
- **Test page:** **Run All Tests** on `/dashboard/test` starts but never finishes.
- **Different profile links:** the site and the README link to different LinkedIn profiles.
- **Unused components:** `link-verifier`, `live-chat-help`, `system-test`, `theme-toggle` and `vulnerability-test` are never imported.
- **Duplicate files:** `vulnerability-scanner.tsx` exists in both `components/` and `components/integration/`, and `use-toast.ts` in both `hooks/` and `components/ui/`.
- **Unused stylesheet:** `styles/globals.css` is not imported. The app uses `app/globals.css`.
