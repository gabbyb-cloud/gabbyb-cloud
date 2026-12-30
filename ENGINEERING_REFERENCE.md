# Historical profile engineering reference

This is the preserved previous profile README and its documented evidence. The selected project list and contribution counts were current at the time of that version; see README.md for the updated selection.

---

![GB Precision Glyph — Software Engineering, Quality and Automation](assets/gb_software_engineering_banner.png)

# Gabby B.

Independent full-stack software engineer in Arizona. I build useful applications, automate tests and troubleshoot technical problems.

**Open to new opportunities.**

[Portfolio](https://gabbyb-cloud.github.io/gabbyb-portfolio-2027/) · [LinkedIn](https://www.linkedin.com/in/gabbyb-cloud) · [Email](mailto:gabbybcloud@proton.me) · [Request résumé](mailto:gabbybcloud@proton.me?subject=Resume%20request)

5 public projects · 5 interactive demonstrations · 3 merged open-source contributions.

## What I do

- Build applications that turn information into useful results.
- Write tests that catch mistakes and make software easier to maintain.
- Design workflows that can recover when a step fails.

## Featured projects

- **[DocuLens](https://github.com/gabbyb-cloud/doculens)** organizes plain-text invoices into checked, editable data for JSON export. Demonstrates application development, parsing and validation. [Try the demo](https://gabbyb-cloud.github.io/gabbyb-portfolio-2027/demos/doculens.html?mode=try).
- **[Ticket Desk QA](https://github.com/gabbyb-cloud/ticket-desk-qa-portfolio)** checks sign-in, access and support ticket updates. Demonstrates API testing, browser automation and access control. [Explore the simulation](https://gabbyb-cloud.github.io/gabbyb-portfolio-2027/demos/ticket-desk.html?mode=try).
- **[Order Fulfillment](https://github.com/gabbyb-cloud/order-fulfillment-temporal)** explores how orders recover from failed payment or inventory steps. Demonstrates backend workflows, retries and recovery. [Explore the simulation](https://gabbyb-cloud.github.io/gabbyb-portfolio-2027/demos/order-fulfillment.html?mode=try).

## Engineering Lab

- **[Verbose Fortnight](https://github.com/gabbyb-cloud/verbose-fortnight)** investigates a historical access-control defect and its correction. Demonstrates Python testing and defect analysis. [Explore the simulation](https://gabbyb-cloud.github.io/gabbyb-portfolio-2027/demos/verbose-fortnight.html?mode=try).
- **[Linux Operations Lab](https://github.com/gabbyb-cloud/linux-operations-lab)** practices service troubleshooting and recovery checks. Demonstrates Linux, Bash and networking. [Explore the simulation](https://gabbyb-cloud.github.io/gabbyb-portfolio-2027/demos/linux-operations.html?mode=try).

[Visit the Engineering Lab](https://gabbyb-cloud.github.io/gabbyb-portfolio-2027/#lab) for small validation and API examples. Demos use fictional data. DocuLens runs its plain-text parser; the other four experiences simulate behavior in the browser.

## Open-source contributions

Three contributions authored by `gabbyb-cloud` and merged after maintainer review. Status verified December 11, 2026.

- **[RTC-Tools #1964](https://github.com/rtc-tools/rtc-tools/pull/1964)** — tests protecting missing-value metadata in exported scientific data; merged December 9.
- **[Market Data Sanity Checker #369](https://github.com/pacocartones/market-data-sanity-checker/pull/369)** — tests for configurable stale-price thresholds; merged December 7.
- **[PromptPrinter #517](https://github.com/BajKasum/PromptPrinter/pull/517)** — tests for article dates across time zones and calendar boundaries; merged December 3.

<details>
<summary>Test evidence, limitations and AI assistance</summary>

RTC-Tools: 16/16 targeted post-rebase local tests passed, 4/4 intended mutations detected, Ruff lint and formatting passed, and [final CI passed](https://github.com/rtc-tools/rtc-tools/actions/runs/48315781841). The full local suite was not rerun after rebasing. Earlier full-suite failures and errors also occurred on unchanged upstream code in the local ARM64 environment. No production changes or new dependencies were introduced by this contribution.

Market Data Sanity Checker: 22 targeted tests and 1,306 full-suite tests passed across 84 files; typecheck and lint passed. PromptPrinter: 39 targeted tests passed; full suite recorded 5,401 passed, 2 skipped and 0 failed. Browser end-to-end tests were not run locally. Results describe the documented historical runs.

ChatGPT assisted engineering analysis, implementation guidance and verification planning; I executed the local project tests and Git operations. AI assistance is disclosed in the linked contributions. AI assistance also supported this portfolio and profile refinement and its local verification.

DocuLens does not perform OCR, PDF extraction or AI inference in the portfolio demo. Its optional AI mode has not been verified end to end. Simulations do not execute production services, live tests, Python or system commands. Source repositories retain their licenses and detailed verification scope.

</details>

## Technical skills

**Development:** TypeScript · JavaScript · Python · React · Node.js · Express · FastAPI · SQL

**Testing:** Playwright · Vitest · pytest · Zod · regression and mutation testing

**Systems:** PostgreSQL · Temporal · Docker · Linux · Bash · Git · GitHub Actions

These reflect project experience, not certifications or equal proficiency.

---

© 2026 gabbyb-cloud. Original profile materials — all rights reserved, subject to applicable law, GitHub Terms and existing licenses. Linked repositories retain their licenses; no additional license granted.
