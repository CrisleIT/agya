# Antigravity CLI Accounts (`agya`)

🌐 **Language:** **English** · [Italiano](README.it.md)

Fast and safe Google multi-account profile manager for **Google Antigravity CLI (`agy`)** on **Linux**.

Store multiple Google profiles on the same Linux system, inspect live token validity and Google AI subscription plans, switch the active global account in one command, or run isolated one-off commands with a specific profile while keeping local conversation history unified (`/resume` and `--resume`).

**Intended purpose:** `agya` is **not** designed to bypass or circumvent usage limits or quotas. It exists to let you use the **right Google account for each project**—for example, using your **company/work account** for business development and your **personal account** for personal projects.

> **Legal & Affiliation Notice:** This is an independent, **unofficial** open-source utility. It is not affiliated with, endorsed by, sponsored by, or supported by Google LLC. *Google* and *Google Antigravity* are trademarks of their respective owners.

---

## Key Features

- **Instant permanent switch (`agys`)**: sets the active default Google account for all `agy` commands.
- **Isolated on-the-fly execution (`agyas`)**: runs `agy` with a specific profile **without** altering your global default account (supports prompts, flags, and `--resume=<ID>`).
- **Live token & Google AI plan check (`agya list`)**:
  - Verifies session validity in parallel via the official `agy-bin acp` interface.
  - Automatically refreshes expired short-lived OAuth access tokens when a valid `refresh_token` exists, or clearly flags revoked/expired logins (`Scaduto (login)`).
  - Displays the active Google AI tier returned by the backend (`Google AI Pro (Attivo)`, `Google AI Plus (Attivo)`, `Google AI Ultra (Attivo)`, `Free (Nessun abb. attivo)`).
  - Supports `--offline` (`--cached`) for instant offline inspection from cached metadata.
- **Anti-corruption token protection**: strictly checks that the email in `meta.json` matches the email inside the OAuth token before saving or syncing any credentials.
- **Unified local sessions**: shares conversations, summaries, and `brain/` directories across profiles on the same Linux user so you can list and resume any local session via `/resume` or `--resume=<id>`.
- **Smart `agy` wrapper**: transparently translates `--resume=<id>`, `--resume <id>`, `-r <id>`, and `resume <id>` to the native `--conversation` flag and syncs refreshed tokens on exit.
- **Portable Linux installation**: installs cleanly for both standard Linux users (`~/.local/bin`) and `root` (`/usr/local/bin`), with idempotent Bash tab completion.

---

## Architecture

The repository consists of two lightweight Bash scripts using Python 3 standard library helpers (zero external dependencies):

1. **[`agy-account`](agy-account)** (linked as `agya`, `agys`, `agyas`, `agy-account`, `agy-switch`, `agy-as`):
   - Stores isolated profiles under `~/.agy-accounts/profiles/<name>/` (`0700` directories, `0600` `token.json` files).
   - Handles login, saving, live verification via `agy-bin acp`, permanent switching, on-the-fly runs (`agyas`), dedicated sub-shells, and local conversation unification.
2. **[`agy-wrapper`](agy-wrapper)** (installed as `agy`):
   - Preserves the official native binary untouched as `agy-bin`.
   - Translates `--resume` flags and safely syncs refreshed tokens back to the active profile on exit.

---

## Requirements

- **Linux** with **Bash**
- Official **[Google Antigravity CLI](https://antigravity.google) (`agy`)** already installed and available in `PATH` (or `~/.local/bin` / `/usr/local/bin`)
- **Python 3** (standard library only)

---

## Installation

```bash
git clone https://github.com/crisleit/agya.git
cd agya
chmod +x agy-account agy-wrapper
./agy-account install
source ~/.bashrc
```

What `./agy-account install` does:
1. Locates the official Antigravity CLI executable and preserves it as `agy-bin` without modifying it.
2. Installs the `agy` wrapper and `agya`, `agys`, `agyas`, `agy-account`, `agy-switch`, `agy-as` links into `~/.local/bin` (and `/usr/local/bin` when writable).
3. Unifies existing local conversations across profiles.
4. Configures idempotent Bash tab completion in `~/.bashrc`.

> If `~/.local/bin` is not already in your `PATH` and you ran without `sudo`, add to `~/.bashrc`:
> ```bash
> export PATH="$HOME/.local/bin:$PATH"
> ```

---

## Quick Start

### 1. Save or log in to Google profiles

Save the currently logged-in `agy` session:
```bash
agya save personal
```

Authenticate a new profile through the official `agy-bin` login flow:
```bash
agya login work
```

### 2. Inspect token status & Google AI plans

```bash
agya list
```

Example output:
```text
Profili Google Account configurati per AGY:

    PROFILO          EMAIL GOOGLE                 SCADENZA TOKEN       STATO TOKEN      ABBONAMENTO AI
--- ---------------- ---------------------------- -------------------- ---------------- -------------------------
*   work             name@company.example         2026-11-28 04:20:11  Attivo           Google AI Pro (Attivo)
    personal         user@personal.example        2026-11-28 04:25:19  Attivo           Google AI Pro (Attivo)
    test             demo@test.example            2026-11-28 04:25:21  Attivo           Free (Nessun abb. attivo)
```

Read cached status instantly without network calls:
```bash
agya list --offline
```

Check the active profile:
```bash
agya whoami
```

### 3. Switch permanently (`agys`) or run on the fly (`agyas`)

Switch the global default profile used by `agy`:
```bash
agys work
agy
```

Run a single `agy` command with another profile **without** touching the global default:
```bash
agyas personal
agyas personal -p "Summarize this repository"
agyas personal --resume=<CONVERSATION_ID>
```

Open a sub-shell scoped to a specific profile:
```bash
agya shell work
```

### 4. Resume local conversations

```bash
agya resume
agy --resume=<CONVERSATION_ID>
```

---

## Command Reference

| Command | Aliases | Description |
| :--- | :--- | :--- |
| `agya list [--offline]` | `agya ls` | Live-check tokens, auto-refresh, and Google AI subscription tier |
| `agya whoami [--offline]` | `agya status`, `current` | Show active profile, email, token state, AI plan, and session count |
| `agys <name>` | `agya switch <name>`, `use` | Permanently switch the global default profile for `agy` |
| `agyas <name> [args...]` | `agya run <name>`, `exec` | Run `agy` with `<name>` on the fly without changing global default |
| `agya login <name>` | `agya add <name>`, `new` | Run official `agy` sign-in in an isolated workspace and save profile |
| `agya save <name>` | `agya import <name>` | Save the currently active `agy` session as `<name>` |
| `agya shell <name>` | — | Launch a sub-shell scoped to profile `<name>` |
| `agya resume [id]` | `sessions`, `history` | List recent unified local conversations or resume `[id]` |
| `agya repair` | `fix-conversations` | Merge and re-link local conversation databases across profiles |
| `agya sync` | — | Sync refreshed active token back to the matching profile |
| `agya rename <old> <new>` | — | Rename an existing profile |
| `agya remove <name>` | `rm`, `delete` | Delete a stored profile (with confirmation) |
| `agya install` | — | Install/update wrapper, symlinks, and Bash tab completion |
| `agya version` | `--version`, `-v` | Print current version of Antigravity CLI Accounts |
| `agya help` | `--help`, `-h` | Show inline CLI help |

> Detailed multilingual documentation (including a dedicated deep-dive on `agyas`) is available in the **GitHub Wiki** (`Home` -> `EN-Home` / `IT-Home`).

---

## Security, Privacy & Google Terms Compliance

This project is designed around local credential safety and compliance with the **Google Terms of Service** and **Google Antigravity Additional Terms of Service**:

1. **Official binary & protocol only (`agy-bin`)**:
   - `agya` does not modify `agy-bin`, does not extract OAuth client secrets, does not call undocumented internal endpoints directly, and does not act as an OAuth bridge/proxy for unauthorized third-party clients.
   - Sign-in, execution, and account/tier checks (`agy-bin acp`) run exclusively through the official binary installed by the user.
2. **Using the right account for each project (no quota circumvention):**
   - `agya` is **not** designed to bypass usage limits or quotas. It is meant to let you use the **right Google account for each project**—for example, using your **company account** for corporate development and your **personal account** for personal projects.
   - **Notice:** Do not use multiple accounts or automation to circumvent service quotas, rate limits, or `429` (`RESOURCE_EXHAUSTED`) limits, as doing so may violate Google's Terms of Service and lead to account suspension.
3. **Local-only credential storage**:
   - OAuth tokens remain strictly local (`~/.agy-accounts/profiles/<name>/token.json`, `0600` permissions, `0700` directories). Never commit `~/.agy-accounts` or token files to Git repositories.

---

## Author & License

- **Developer:** Cristian Salvo Leonardi
- **Project codename:** `agya`
- **Website:** [https://www.crisle.it](https://www.crisle.it)
- **Development:** Developed using Artificial Intelligence (AI) systems
- **License:** [Apache License 2.0](LICENSE) (see [NOTICE](NOTICE) — applies solely to the files in this repository; Google Antigravity CLI remains governed by Google's Terms of Service)

---

> [!CAUTION]
> **⚠️ Disclaimer — No Automatic Account Rotation**
>
> **Antigravity CLI Accounts (`agya`)** will **never implement automatic account rotation** (nor automatic failover upon hitting usage limits, rate limits, or `429` errors), as doing so would constitute a violation of the Terms of Service of the original software (**Google Antigravity**).
>
> Profile selection and switching happen strictly through explicit manual action by the user.
