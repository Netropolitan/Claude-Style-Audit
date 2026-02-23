# /style-audit — CSS Design System Audit for Claude Code

A Claude Code skill that audits your CSS files against your project's design system and style guide. Spawns 5 specialized agents across 6 phases: two auditors scan in parallel (buttons/hovers + CSS patterns), findings are presented by severity for your approval, fixes are applied one-at-a-time with git checkpoints, and independently verified.

## The Problem

Design systems drift. Components accumulate custom button colors, hardcoded hex values, inconsistent hover states, and ad-hoc spacing that diverge from the global design tokens. Manual CSS reviews are tedious and miss subtle specificity conflicts. The most common violation — inconsistent button hover colors — is nearly invisible in code review but immediately obvious to users.

## How It Works

```
Phase 1: Checkpoint
  git tag + stash uncommitted work + create evidence dir
        |
        v
Phase 2: Audit (parallel)
  hover-sentinel scans buttons/hovers ----+
                                           +--> findings collected
  pattern-scout scans CSS patterns -------+
        |
        v
Phase 3: Report
  Findings grouped by severity (Critical > High > Medium > Low > Info)
  Presented with IDs (BTN-001, CSS-001)
        |
        v
  === USER APPROVAL GATE ===
  Select: all | critical+high | specific IDs | none (audit-only)
        |
        v
Phase 4: Plan Fixes
  Group related fixes by file and type
        |
        v
  === USER APPROVAL GATE ===
  Approve fix plan
        |
        v
Phase 5: Apply Fixes (sequential loop)
  For each fix:
    checkpoint commit -> stylist implements -> inspector verifies CSS
    VERIFIED -> next fix | FAILED -> rollback, retry once, skip
        |
        v
Phase 6: Final Report
  Executive summary, fixed/deferred/skipped tables
```

Five agents drive the process:

| Agent | @name | What They Do |
|-------|-------|--------------|
| **Team Lead** | `style-lead` | Orchestrates the workflow, presents findings, handles approvals, plans fixes |
| **Button & Hover Auditor** | `hover-sentinel` | Scans for button color violations, hover inconsistencies, focus/active gaps |
| **CSS Pattern Auditor** | `pattern-scout` | Scans for hardcoded colors, spacing violations, typography drift |
| **Fix Implementer** | `stylist` | Applies one CSS fix at a time with precision |
| **Verifier** | `inspector` | Reads CSS to verify fixes are correct, checks for regressions |

## What It Audits

### Button & Hover Categories (hover-sentinel)

| Category | Examples |
|----------|----------|
| Button Color Violations | Components defining own button colors instead of using global utilities |
| Hover State Inconsistencies | Custom `:hover` rules that bypass global system, wrong colors, transforms on buttons |
| Focus & Active State Gaps | Missing `:focus-visible`, `outline: none` without replacement |
| Interactive Element Transitions | Missing transitions, `transition: all`, non-standard values |

### CSS Pattern Categories (pattern-scout)

| Category | Examples |
|----------|----------|
| Hardcoded Colors | Hex codes, `rgb()`, `rgba()` used instead of CSS variables |
| Typography Violations | Wrong text color hierarchy, non-standard font sizes/weights |
| Spacing Violations | Arbitrary pixel values instead of spacing variables |
| Border Radius Inconsistencies | Custom values instead of design token radius |
| Surface & Card Patterns | Non-standard card backgrounds, borders, hover states |
| Form Input Consistency | Inputs with non-standard focus states, backgrounds, borders |

## Adapting to Your Design System

This skill is designed to work with **any CSS design system**. The auditor agents need a **source of truth** to compare against. The team lead reads these from your project and includes them in each auditor's prompt:

1. **A CSS style guide** — a markdown document describing your design rules, button system, color hierarchy, etc.
2. **Global utility classes** — the actual CSS definitions of your button/card/form utilities
3. **CSS variable definitions** — your `:root` design tokens (colors, spacing, typography, radius, etc.)

### Setup for Your Project

To get the most out of this skill, ensure your project has:

1. **A style guide document** — e.g., `docs/CSS_STYLE_GUIDE.md` or similar. This is the rules document that auditors check against.
2. **Global CSS with design tokens** — e.g., `src/index.css` with `:root` variables and utility classes.
3. **Component CSS files** — the files being audited for drift.

The skill will prompt for the locations of these files if it can't auto-detect them.

## Prerequisites

- **Claude Code** with [Agent Teams](https://docs.anthropic.com/en/docs/claude-code) enabled
- A git repository (the skill creates checkpoint tags for safe rollback)
- A CSS-based frontend project with a design system / style guide

## Installation

### Quick Install (one command)

```bash
curl -fsSL https://raw.githubusercontent.com/Netropolitan/Claude-Style-Audit/main/install.sh | bash
```

This downloads the skill, places it in `~/.claude/skills/style-audit/`, and enables Agent Teams in your settings. Restart Claude Code after running it.

### Manual Install

#### 1. Enable Agent Teams

Agent Teams is required for this skill. Add the following to your `~/.claude/settings.json`:

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

If the file already exists, merge the `env` block into your existing settings. Restart Claude Code after making this change.

#### 2. Install the Skill

```bash
mkdir -p ~/.claude/skills/style-audit
cp skill/SKILL.md ~/.claude/skills/style-audit/SKILL.md
```

#### 3. Verify

Start a new Claude Code session and type `/style-audit` — you should see the skill activate and begin Phase 1.

### Uninstall

```bash
rm -rf ~/.claude/skills/style-audit
```

To also disable Agent Teams, remove the `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` line from `~/.claude/settings.json`.

## Usage

Invoke with `/style-audit` and optionally specify scope, focus, fix mode, and severity:

### Full audit of all CSS

```
/style-audit
Run a full CSS style audit of this project
```

### Button and hover audit only

```
/style-audit
Audit only button and hover styles
Focus: buttons
```

### Colors audit only

```
/style-audit
Check for hardcoded colors that should use CSS variables
Focus: colors
```

### Audit-only (no fixes)

```
/style-audit
Audit all CSS but don't fix anything -- just give me the report
Fix mode: audit-only
```

### Critical and high only

```
/style-audit
Full audit but only show critical and high severity findings
Severity threshold: high
```

### Specific directory

```
/style-audit
Audit only the components directory
Scope: src/components/
```

## How the Agents Work

### hover-sentinel (Button & Hover Auditor)
- Scans all CSS files for button-related selectors with color properties
- Detects custom hover definitions that bypass global utility classes
- Flags `transform`, `scale`, or `box-shadow` on button hovers
- Identifies missing `:focus-visible` and `:active` states
- Reports missing or non-standard transitions on interactive elements

### pattern-scout (CSS Pattern Auditor)
- Finds hardcoded hex, rgb, rgba, hsl values that should be CSS variables
- Checks text color hierarchy against the design system
- Validates spacing values match the spacing scale
- Detects border-radius values that don't match design tokens
- Audits card/surface patterns for consistency
- Checks form inputs against the standard pattern

### stylist (Fix Implementer)
- Applies exactly one CSS fix at a time
- **CSS-only changes** — never modifies JS/TS/HTML files
- Never deletes CSS rules — replaces wrong values with correct ones
- Team lead handles all git operations

### inspector (Verifier)
- Reads the modified CSS file to confirm the fix is correct
- Checks for CSS syntax errors and regressions in surrounding rules
- Verifies the fix uses correct CSS variables from the design system
- Provides VERIFIED or FAILED verdicts with evidence

## Safety Guarantees

| Guarantee | How |
|-----------|-----|
| **Full rollback** | Git checkpoint tag before any changes; `git reset --hard` to undo everything |
| **Per-fix rollback** | Checkpoint commit before each fix; failed fixes are reverted immediately |
| **CSS-only changes** | Stylist never modifies JS, TS, HTML, or config files |
| **No rule deletion** | Wrong values are replaced, not deleted — preserves CSS structure |
| **No remote push** | All changes stay local — you decide when to push |
| **User approval gates** | You approve which findings to fix AND the fix plan before any code changes |
| **Retry limit** | Max 2 attempts per fix, then deferred — no infinite loops |
| **Component boundaries** | One component's CSS per fix — no cross-file batching |

## Evidence Trail

The skill saves all evidence to `style-audit-evidence/` in your project root:

| File | Contents |
|------|----------|
| `checkpoint.json` | Starting state (tag, branch, commit, stash status) |
| `button-findings.json` | Raw button/hover findings from hover-sentinel |
| `pattern-findings.json` | Raw CSS pattern findings from pattern-scout |
| `audit-report.json` | Compiled report sorted by severity |
| `fix-plan.json` | Approved fix plan grouped by file |
| `final-report.md` | Executive summary with fixed/deferred/skipped tables |

## Severity Definitions

| Level | Meaning | Example |
|-------|---------|---------|
| **Critical** | Interactive element has no hover/focus state, or hover color clashes (wrong color family) | Green hover on a red danger button |
| **High** | Component defines own button colors bypassing global utilities | Custom `.my-btn-success` with hardcoded hover |
| **Medium** | Hardcoded color that should be a variable, typography off-hierarchy | `color: #60a5fa` instead of `var(--color-accent)` |
| **Low** | Minor inconsistency in radius, transition values | `border-radius: 8px` when system uses `6px` |
| **Info** | Best practice not followed but visually acceptable | Missing transition on a secondary element |

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Skill not found when typing `/style-audit` | Ensure `SKILL.md` is at `~/.claude/skills/style-audit/SKILL.md` and restart Claude Code |
| "Agent Teams not enabled" error | Add `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS: "1"` to `~/.claude/settings.json` and restart |
| Too many findings | Narrow scope (`Scope: src/components/`) or raise threshold (`Severity threshold: high`) |
| Auditors don't know my design system | Ensure you have a style guide doc and CSS variables file; the team lead will prompt for locations |
| Fix failed verification | Automatically deferred — check final report for details |
| Want to undo all changes | Run `git reset --hard style-audit/checkpoint-...` (tag shown in the report) |

## License

MIT License. See [LICENSE](LICENSE) for details.
