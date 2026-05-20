# Java PR Review — IntelliJ Setup Guide

Three ways to run the review in IntelliJ, from simplest to most integrated.

---

## Option 1 — Live Templates (Recommended — Works with Any AI Chat)

Live Templates let any developer type a short abbreviation + Tab and have the
full review prompt instantly inserted into Copilot Chat, JetBrains AI Chat,
or even a plain text file.

### Install
`File → Manage IDE Settings → Import Settings → java-pr-review-live-templates.xml`

Or manually copy to:
- **Windows**: `%APPDATA%\JetBrains\<product><version>\templates\`
- **macOS**: `~/Library/Application Support/JetBrains/<product><version>/templates/`
- **Linux**: `~/.config/JetBrains/<product><version>/templates/`

### Available Shortcuts

| Type this + Tab | Does |
|-----------------|------|
| `jrev` | Full 8-pillar PR review |
| `jsec` | Security-only fast scan |
| `jres` | Resilience / timeout / circuit breaker audit |
| `jtx`  | Transaction & data integrity check |

### Workflow
1. Open Copilot Chat or JetBrains AI Chat panel in IntelliJ
2. Type `jrev` + `Tab` → prompt expands instantly
3. Copilot/AI reviews the active file and produces the full report

---

## Option 2 — JetBrains AI Assistant Prompt Library

If your org uses JetBrains AI Assistant (separate licence from Copilot),
the `.idea/aiPrompts/` folder gives you named prompts accessible from the AI panel.

### Files provided
```
.idea/aiPrompts/
├── pr-review.md          ← Full 8-pillar review
├── security-scan.md      ← Fast security scan
└── resilience-review.md  ← Timeout / CB / retry audit
```

### Setup
1. Commit the `.idea/aiPrompts/` folder to your repository
2. Open JetBrains AI Assistant panel (`Alt+Shift+A` / `Cmd+Shift+A`)
3. Click the **Prompts** icon → your prompts appear by name
4. Select the file to review → click the prompt

> Note: `.idea/` is often gitignored for personal settings.
> For shared team prompts, add this exception to `.gitignore`:
> ```
> !.idea/aiPrompts/
> ```

---

## Option 3 — Copilot Chat with Manual Paste (No Setup Required)

For developers who want zero setup — keep the prompts in `docs/review-prompts/`
as plain markdown files. Developer opens the file, copies the content, pastes
into Copilot Chat in IntelliJ.

```
docs/review-prompts/
├── pr-review.md
├── security-scan.md
└── resilience-review.md
```

Less ergonomic, but works immediately with no IDE configuration.

---

## copilot-instructions.md — Works in All IDEs

The `.github/copilot-instructions.md` file is IDE-agnostic.
GitHub Copilot reads it in both VS Code and IntelliJ.
It silently enforces your standards on every Copilot suggestion:
- BigDecimal for money (never double/float)
- Constructor injection
- @Valid on all request bodies
- Explicit timeouts on external calls
- etc.

**Commit this file once and the whole team benefits regardless of IDE.**

---

## Mixed Team Setup (VS Code + IntelliJ)

```
your-repo/
└── .github/
    ├── copilot-instructions.md        ← Works in both IDEs ✅
    └── prompts/                       ← VS Code only (prompt files)
        ├── pr-review.prompt.md
        ├── security-scan.prompt.md
        └── resilience-review.prompt.md
└── .idea/
    └── aiPrompts/                     ← JetBrains AI Assistant
        ├── pr-review.md
        ├── security-scan.md
        └── resilience-review.md
└── docs/
    └── review-prompts/               ← Fallback for any IDE / any AI tool
        ├── pr-review.md
        └── security-scan.md
java-pr-review-live-templates.xml     ← IntelliJ Live Templates (import once)
```

The review logic is identical across all three paths —
maintained in one place (`docs/review-prompts/`) and mirrored to the
IDE-specific locations.

---

## Recommended Team Working Agreement

> Before raising any PR, run `/jrev` (IntelliJ) or `/pr-review` (VS Code)
> in your AI Chat panel. Fix all CRITICAL and MAJOR findings before requesting review.
> Attach the review report output as a PR comment.

Making the report a PR comment (paste into GitHub PR description or a comment)
gives reviewers instant context and creates a lightweight audit trail.
