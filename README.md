# Moss (v0.1.0)

**A fast, 100% offline, terminal-inspired local LLM workspace built with Rust, Tauri v2, and SQLite — powered by Ollama.**

> **Release-Only Repository:** This repository hosts the official Windows installer releases, documentation, and Vulnerability Disclosure / Bug Hunt policy for Moss. Source code is currently closed-source while under active testing.

---

## Why Moss? (Beyond a Basic Wrapper)

Most local LLM UIs run inside a heavy browser tab and lose track of context in long conversations. Moss is engineered specifically for developers who want native desktop speed, terminal ergonomics, and real context engineering:

- **Stateful Memory Bucket (Structured Working Memory):** Automatically compacts older conversation turns into structured working memory (`GOAL`, `DECISIONS`, `COMPLETED`, `NEXT`), with visual diffing and support for assigning a lightweight **Custom Background Compactor Agent** (e.g., `gemma3:1b` or `qwen2.5:1.5b`) so your main coding/reasoning model stays fast.
- **Cross-Model Context Handoff & Project Buckets:** Switch models mid-conversation (e.g., from a reasoning model to a coder model) — the new model immediately inherits the Memory Bucket. Group related chats into persistent **Project Buckets**.
- **Conversation Forking & Dynamic Context Shrinking:** Fork any conversation at any point to explore branches cleanly while preserving or shrinking older turns via Memory Bucket compaction.
- **Local RAG & Document Parsing:** Attach PDFs (parsed cleanly in Rust), code files, or images (for vision-capable models) with local embeddings (`nomic-embed-text`) — zero cloud calls.
- **Native Hardware Telemetry:** Real-time **VRAM usage, GPU temperature, CPU RAM usage, tokens/sec (`t/s`)**, thermal/RAM warnings, and an input-bar circular context fill gauge.
- **Developer-First UX:** Native KaTeX math rendering, 10 high-contrast dark & light themes (including `Cozy Orange`, `TV Girl`, and terminal themes), customizable fonts, background generation while switching chats, and `Alt+Space` global quick-toggle.

---

## Installation (Windows x64)

1. Install and run **[Ollama](https://ollama.com)** locally (`ollama serve`).
2. Download `Moss_0.1.0_x64-setup.exe` from the **[Releases](../../releases)** page.
3. Verify the installer checksum before running (recommended):

```powershell
Get-FileHash .\Moss_0.1.0_x64-setup.exe -Algorithm SHA256
```

**Expected SHA-256 (`v0.1.0`):**
```text
1A2A56E0095ED569FAE0863A8B71D2C9A08E3681FDDF8D0E3A5DB3C42ABCBBC6
```

### Windows SmartScreen Notice
Because Moss v0.1.0 is an indie release without a paid EV code-signing certificate yet, Windows Defender SmartScreen may show *"Windows protected your PC"*.
1. Verify the SHA-256 hash above matches your downloaded `.exe`.
2. Click **More info** -> **Run anyway**.

---

## Recommended Local Models (8GB VRAM)

| Purpose | Recommended Ollama Model |
| :--- | :--- |
| General Chat / Math / Reasoning | `qwen3:8b` or `qwen2.5:7b` |
| Coding | `qwen2.5-coder:7b` |
| Background Memory Compactor | `gemma3:1b` or `qwen2.5:1.5b` |
| Local RAG Embeddings | `nomic-embed-text` |
| Vision / Images | `qwen2.5vl:7b` or `llava:7b` |

---

## Known Issues (`v0.1.0`)

Being transparent about current limitations while actively iterating:
- **NVIDIA-only GPU Telemetry:** VRAM & GPU temperature polling uses `nvidia-smi`. Systems with AMD/Intel GPUs only will show CPU/RAM stats without GPU VRAM/thermal readings.
- **Scanned PDFs (No OCR yet):** PDF parsing extracts embedded text layers; image-only/scanned PDFs won't extract text yet.
- **Vision Models Required for Images:** Attaching images works only when a vision-capable model (like `qwen2.5vl:7b` or `llava:7b`) is selected; text-only models will ignore image payloads.
- **Unsigned Installer:** Windows SmartScreen warns on first launch until a code-signing certificate is added.

---

## Bug Hunt & Security (VDP)

Found a security vulnerability, crash, or logic bug? Moss runs an indie **Vulnerability Disclosure Program (VDP)** — see **[SECURITY.md](./SECURITY.md)** for scope, Hall of Fame credits, and responsible disclosure instructions.