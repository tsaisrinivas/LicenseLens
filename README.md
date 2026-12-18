# LicenseLens
Zero-dependency browser calculator modeling enterprise SaaS license waste, 3-year NPV/IRR recovery, payback period, and employee offboarding access risk.

# LicenseLens — Software Waste & Access Risk Calculator

**Live Web App:** https://tsaisrinivas.github.io/licenselens/

LicenseLens is a zero-dependency, browser-based executive calculator that quantifies annual SaaS license waste, 3-year Net Present Value (NPV), Internal Rate of Return (IRR), payback period, and orphaned-access exposure caused by employee offboarding gaps.

--------------------------------------------------------------------------------------------------------------------------------------------------------------------

## 1. Business Problem & Origin
While managing Okta–Salesforce identity governance across 2,000+ enterprise users and implementing a two-stage offboarding protocol that reclaimed 50 dormant licenses, a consistent pattern emerged: IT teams view unused software seats as routine cleanup, whereas finance and leadership need a clear dollar-and-risk business case to fund automation.

LicenseLens translates that operational workflow into a 30-second diagnostic tool designed for non-technical executives, IT leaders, and university administrators.

--------------------------------------------------------------------------------------------------------------------------------------------------------------------

## 2. How It Works & Financial Methodology
* **Three Value Drivers:** Models annual savings across (1) unused/dormant license reclamation, (2) former-employee ("orphaned") account removal, and (3) reclaimed IT administration hours.
* **Capital Budgeting Engine:** Computes 3-year **NPV** using standard discounted cash flows (`CF_t / (1 + r)^t`), solves **IRR** via a bounded numerical bisection algorithm, calculates exact **Payback Period (months)**, and renders a **5×5 Sensitivity Matrix** across utilization waste and seat cost assumptions.
* **Synthetic Presets & Data Note:** All four pre-loaded scenarios (*University / Business School*, *Mid-Sized Global Company*, *Fast-Growing Startup*, and *Global Enterprise*) use **synthetic, non-proprietary inputs** calibrated to published 2026 industry benchmarks and real-world enterprise ratios. No client or personal data is included or collected.

--------------------------------------------------------------------------------------------------------------------------------------------------------------------

## 3. Tech Stack & Security Architecture
Built as a single self-contained `index.html` file with **zero third-party libraries, zero CDNs, and zero backend servers** so it loads instantaneously and cannot leak user inputs:
* **Frontend & Visualization:** Semantic HTML5, CSS3 (including `@media print` 1-page executive PDF export), ES6 JavaScript, and custom inline SVG charts constructed via `document.createElementNS`.
* **Security Hardening:**
  * Strict `Content-Security-Policy` (`default-src 'none'`, `connect-src 'none'`, `object-src 'none'`, `form-action 'none'`).
  * Zero XSS sinks — no `innerHTML` usage anywhere in the codebase; all DOM updates use safe node APIs (`textContent`, `replaceChildren`, `setAttribute`).
  * Defensive numeric clamping (`Number.isFinite`) with division-by-zero guards across all financial calculations.
* **Development Workflow:** Product architecture, financial modeling, benchmark calibration, and security specification led by the author, leveraging AI-assisted coding workflows for rapid prototyping and verification.

--------------------------------------------------------------------------------------------------------------------------------------------------------------------

## 4. Industry References & Benchmarks
1. **Zylo (2026).** *2026 SaaS Management Index* — Benchmarks on SaaS utilization (54% average utilization; 36% unused vs. target), decentralized purchasing (81% business-unit controlled), and annual license waste ($9.5M average for 501–2,500 employee firms; $9,455 median spend/employee). [zylo.com/news/2026-saas-management-index](https://zylo.com/news/2026-saas-management-index)
2. **IBM Security & Ponemon Institute (2026).** *Cost of a Data Breach Report 2026* — Global breach cost benchmarks ($4.99M global average; $11.5M U.S. average; 247-day average containment cycle) and impact of access-control gaps and security automation. [ibm.com/reports/data-breach](https://www.ibm.com/reports/data-breach)
