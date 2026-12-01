# PhishShield AI (v4.5 Enterprise Engine)

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-06b6d4?style=for-the-badge&logo=vercel&logoColor=white)](https://phishshieldaiwebthreatdetectiondigi.vercel.app)

**Live Application:** [https://phishshieldaiwebthreatdetectiondigi.vercel.app](https://phishshieldaiwebthreatdetectiondigi.vercel.app)

**PhishShield AI** is a Web Threat Detection & Digital Trust Intelligence dashboard designed to analyze domains, detect typosquatting and homograph attacks, audit Certificate Authority (CA) integrity, evaluate third-party web applications, and protect users against SMS smishing and vishing scams.

---

## Key Features

### 1. URL & Typosquatting Scanner
* **Levenshtein Distance Analysis:** Computes exact edit distance between target inputs and a built-in registry of high-value domains (Banking, UPI/Fintech, E-Commerce, Government, Telecom, and Global Tech).
* **Homograph & Leetspeak Detection:** Normalizes visually deceptive character substitutions (e.g., `rn` $\rightarrow$ `m`, `1` $\rightarrow$ `l`, `0` $\rightarrow$ `o`, `@` $\rightarrow$ `a`) to catch lookalike domains like `arnazon-india.xyz` or `www.netf1ix.com`.
* **TLD & Raw IP Risk Scoring:** Flags high-risk disposable top-level domains (`.xyz`, `.top`, `.info`, `.tk`, etc.) and raw IP host masking, generating a real-time trust score out of 100.

### 2. TLS / Certificate Authority (CA) Audit Engine
* Monitors Certificate Transparency (CT) logs and sub-CA key generation entropy anomalies (including eMudhra root monitoring).
* Displays cryptographic cipher status (`TLS 1.3 / ECDHE-RSA`) and revocation telemetry (`OCSP Stapled`).

### 3. Application Security Assessment
* Evaluates third-party streaming platforms, unverified proxy mirrors (e.g., FMovies, NetMirror, Soap2Day), OAuth endpoints, and missing Content Security Policy (CSP) headers for drive-by malware and pop-under ad script vectors.

### 4. SMS Smishing & Vishing Inspector
* **SMS Analyzer:** Scans message text for artificial urgency cues, sensitive credential harvesting lures (KYC, PAN, OTP, account suspension), and malicious shortlinks.
* **Vishing Caller Audit:** Provides persona-based verification guidance (Bank Representatives, Law Enforcement/Customs, Customer Support) to counter "Digital Arrest" and OTP fraud schemes.

### 5. Collaborative Threat Intelligence & Radar Stream
* **Live Canvas Radar Telemetry:** Real-time animated radar sweep visualizing monitored network nodes and active domain impersonation blips.
* **Crowdsourced Threat Feed:** Displays verified community-reported malicious domains with risk classifications and reporter attribution.

### 6. Emergency Action Hub & AI Security Assistant
* **Helpline 1930 Integration:** One-click access to India's National Cyber Crime Helpline (`1930`) and an interactive incident filing modal pre-formatted for rapid "Golden Hour" reporting.
* **PhishShield AI Chatbot:** Floating interactive assistant trained to answer queries on official domains (e.g., PhonePe), homograph mechanics, CA incidents, and fraud reporting steps.
* **Command Palette (`Ctrl+K` / `Cmd+K`):** Keyboard-driven quick navigation across platform modules.

---

## Tech Stack

This application is engineered as a zero-build, single-file Single Page Application (SPA) deployed on Vercel:

* **Deployment & Hosting:** Vercel
* **Frontend Framework:** React 18 (loaded via UMD CDN)
* **In-Browser Compilation:** Babel Standalone (runtime JSX transformation)
* **Styling:** Tailwind CSS (CDN) with custom glassmorphism utilities and dark-mode cyber palette
* **Icons & Typography:** FontAwesome 6.4, Inter, and JetBrains Mono (Google Fonts)
* **Graphics:** HTML5 Canvas API (Live Threat Telemetry Radar)

---

## Quick Start & Local Development

### Access Live Deployment
Visit the live production app directly on Vercel:
👉 **[https://phishshieldaiwebthreatdetectiondigi.vercel.app](https://phishshieldaiwebthreatdetectiondigi.vercel.app)**

### Run Locally
Because PhishShield AI uses standalone CDN dependencies with zero build-step requirements, you can run it locally in seconds:

```bash
# Clone the repository
git clone <your-repo-url>
cd <your-repo-folder>

# Serve locally using Python 3
python -m http.server 8080

# Or using Node.js (npx)
npx serve .
