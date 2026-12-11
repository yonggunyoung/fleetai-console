# ⚡ FleetAI Console v1.0.0

**Self-Hosted Multi-PC AI Coding Agent Fleet & 30fps H.264 Zero-Trust Remote Control for Windows.**

## Quick Start (30 Seconds)
1. Run **`FleetAI_Console_Setup_v1.0.0.exe`** (or extract `FleetAI_Console_Portable_v1.0.0.zip` and double-click `FleetAI_Console.exe`).
2. Your browser opens automatically at `http://127.0.0.1:8780`.
3. Choose your local Owner Passcode (6+ characters) on the First-Run Setup screen.
4. Click **🩺 Health** in the topbar to verify H.264 video acceleration, detected AI CLIs (`claude`, `codex`, `agy`, `gemini`), and optionally configure Cloudflare Zero-Trust for mobile/anywhere access.
5. Add remote PCs via **＋ PC**: download the auto-generated `FleetAgent_<id>.zip` (contains standalone `FleetAI_Agent.exe` — zero Python required) and double-click `Install_And_Start_Agent.bat` on the target PC.

## Plans & License Activation
- **Free ($0 forever)**: Up to **2 PCs**, 30fps H.264 Remote Desktop, AI Session Studio, Voice AI, Local Zero-Trust Hub.
- **Pro ($79 Lifetime / $14 Monthly)**: **Unlimited PCs**, Multi-Screen Grid, Broadcast Commander + Auto-Fallback, and Agent / Muse REST & SSE API (`/api/muse/*`, `/docs/muse`).
- To activate: click **💎 Free** in the topbar → paste your license key (`FLEET-PRO-...`, Lemon Squeezy, or Gumroad key) → click **Activate Key**.

## Security Architecture
- Local Hub binds strictly to **`127.0.0.1`** (zero LAN/WAN ports opened).
- Optional **Cloudflare Access RS256 JWT** verification + Service Token allowlist.
- **scrypt** salted passcode + 5-attempt brute-force lockout + `HttpOnly / SameSite=Strict` signed cookies.
- Outbound remote agents authenticated with **256-bit HMAC-SHA256** + ±90s replay protection.
- Immutable audit log stored locally at `%LOCALAPPDATA%\FleetAI_Console\logs\audit.jsonl`.

## Data & Uninstall
- All user data is stored cleanly in `%LOCALAPPDATA%\FleetAI_Console`.
- Uninstall anytime from Windows *Installed Apps* (zero leftover system services or Python installations).
