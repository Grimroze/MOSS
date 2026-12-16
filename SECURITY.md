# Security Policy & Vulnerability Disclosure Program (VDP)

We take the security and reliability of **Moss** seriously. Because Moss is an independent solo-dev project distributed as a release-only binary (`v0.1.0`), we run a **non-monetary Vulnerability Disclosure Program (VDP) & Community Bug Hunt** to welcome security researchers, developers, and testers to report issues responsibly.

---

## How to Report a Vulnerability (Private Disclosure)

**Please do NOT open public GitHub Issues for security vulnerabilities.**

1. Go to the **Security** tab of this repository -> **Advisories** -> **Report a vulnerability** (GitHub Private Vulnerability Reporting).
2. Include:
   - Moss version (`0.1.0`) and Windows OS version
   - Clear reproduction steps or a minimal proof-of-concept (PoC)
   - Expected vs. actual behavior and potential security/system impact
   - Screenshots, crash logs, or input payloads (if applicable)

For non-security UI/UX bugs, crashes, or feature issues, please open a standard GitHub Issue.

---

## Scope

### In Scope
- **Local Privilege Escalation / Arbitrary Code Execution** via crafted prompts, Markdown/KaTeX payloads, or attached files (PDF/code/images).
- **XSS / Tauri IPC Exploitation** in the WebView leading to unauthorized Tauri command execution or local filesystem access outside intended user actions.
- **SQLite Injection or Memory Bucket Corruption** causing data loss or unauthorized cross-session/cross-project leakage.
- **Unintended Network Egress** (Moss is designed to stay 100% offline and only communicate with local `127.0.0.1:11434` Ollama APIs).
- **Resource Exhaustion / Infinite Loop Crashes** triggered during streaming, PDF parsing, or Memory Bucket compaction.

### Out of Scope
- Known limitations listed in [README.md](./README.md#known-issues-v010) (NVIDIA-only GPU telemetry, scanned PDFs without OCR, unsigned SmartScreen warning).
- Vulnerabilities inside third-party tools installed separately (e.g., Ollama itself, NVIDIA drivers).
- Social engineering, phishing, or physical access attacks.
- LLM hallucinations or model-generated text quality issues.

---

## Recognition & Rewards (Non-Monetary VDP)

Moss is a free, self-funded indie developer project (no paid cash bounties at this stage). Every valid report receives genuine public credit:

- **Critical / High (RCE, IPC Sandbox Escape, Stored XSS, Unintended Network Leak):**
  - Listed in the **Security Hall of Fame** (with your GitHub/social handle link)
  - Priority credit in **Release Notes** (`v0.1.1+`)
  - Early access to upcoming beta builds & roadmap input
- **Medium / Low (Reproducible Crash, Memory Leak, UI/Context Bug):**
  - Credited in **Release Notes** & Hall of Fame

### Hall of Fame
*(Be the first researcher listed here!)*

---

## Disclosure Timeline

- **Acknowledgment:** Within 48 hours of report submission.
- **Triage & Fix:** Critical issues are prioritized for the next patch release (`v0.1.1`).
- **Public Credit:** Researchers are credited upon fix verification (unless anonymity is requested).