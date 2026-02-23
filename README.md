# /style-audit — CSS Design System Audit for Claude Code

A Claude Code skill that audits your CSS files against your project's design system and style guide. Spawns 5 specialized agents across 6 phases: two auditors scan in parallel (buttons/interactive states + CSS patterns), findings are presented by severity for your approval, fixes are applied one-at-a-time with git checkpoints, and independently verified.

## The Problem

Design systems drift. As a project grows, components quietly accumulate their own hardcoded colors, custom spacing values, one-off border radii, and ad-hoc button styles that diverge from the global design tokens. These inconsistencies are subtle in code review but compound into a UI that feels unpolished — slightly different shades, mismatched hover behaviors, spacing that's 14px here and 16px there.

Manual CSS reviews across dozens of files are tedious, easy to miss things in, and rarely happen. This skill automates the entire process.

## How It Works

```
Phase 0: Discover (or generate) the design system reference
        |
        v
Phase 1: Checkpoint
  git tag + stash uncommitted work + create evidence dir
        |
        v
Phase 2: Audit (parallel)
  hover-sentinel scans buttons/interactive ----+
                                                +--> findings collected
  pattern-scout scans CSS patterns ------------+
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
| **Button & Interactive Auditor** | `hover-sentinel` | Scans for button color violations, inconsistent hover/focus/active states, transition issues |
| **CSS Pattern Auditor** | `pattern-scout` | Scans for hardcoded colors, spacing violations, typography drift, non-standard radii |
| **Fix Implementer** | `stylist` | Applies one CSS fix at a time with precision |
| **Verifier** | `inspector` | Reads CSS to verify fixes are correct, checks for regressions |

## What It Audits

### Button & Interactive State Categories (hover-sentinel)

| Category | Examples |
|----------|----------|
| Button Color Violations | Components defining own button colors instead of using global utilities |
| Hover State Inconsistencies | Custom `:hover` rules that bypass global system, mismatched colors, non-standard effects |
| Focus & Active State Gaps | Missing `:focus-visible`, `outline: none` without replacement, missing `:active` states |
| Interactive Element Transitions | Missing transitions, `transition: all`, non-standard timing values |

### CSS Pattern Categories (pattern-scout)

| Category | Examples |
|----------|----------|
| Hardcoded Colors | Hex codes, `rgb()`, `rgba()` used instead of CSS variables |
| Typography Violations | Wrong text color hierarchy, non-standard font sizes/weights |
| Spacing Violations | Arbitrary pixel values instead of spacing variables or scale |
| Border Radius Inconsistencies | Custom values instead of design token radii |
| Surface & Card Patterns | Non-standard card backgrounds, borders, hover states |
| Form Input Consistency | Inputs with non-standard focus states, backgrounds, borders |

## Design System Discovery

This skill works with **any CSS design system**. It needs a **source of truth** to compare against:

1. **A CSS style guide** — a markdown document describing your design rules, button system, color hierarchy, etc.
2. **Global utility classes** — the actual CSS definitions of your button/card/form utilities
3. **CSS variable definitions** — your `:root` design tokens (colors, spacing, typography, radius, etc.)

### If your project already has a style guide

The team lead auto-detects it (looks for `docs/CSS_STYLE_GUIDE.md`, `STYLE_GUIDE.md`, `docs/design-system.md`, etc.) and uses it as the reference.

### If your project doesn't have a style guide

The team lead reads your global CSS file (`:root` variables, utility classes, base styles), **generates a `docs/STYLE_GUIDE.md`** documenting the implicit design system it finds, and uses that as the reference for the audit. Your project gets a lasting design system document as a bonus artifact.

## Prerequisites

- **Claude Code** with [Agent Teams](https://docs.anthropic.com/en/docs/claude-code) enabled
- A git repository (the skill creates checkpoint tags for safe rollback)
- A CSS-based frontend project with design tokens (`:root` variables, utility classes, or similar)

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

### Button and interactive state audit only

```
/style-audit
Audit only button and interactive state styles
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

### hover-sentinel (Button & Interactive Auditor)
- Scans all CSS files for button-related selectors with color properties
- Detects custom hover/focus/active definitions that bypass global utility classes
- Flags non-standard interactive effects (transforms, shadows on buttons if style guide forbids them)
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
| `button-findings.json` | Raw button/interactive findings from hover-sentinel |
| `pattern-findings.json` | Raw CSS pattern findings from pattern-scout |
| `audit-report.json` | Compiled report sorted by severity |
| `fix-plan.json` | Approved fix plan grouped by file |
| `final-report.md` | Executive summary with fixed/deferred/skipped tables |

## Severity Definitions

| Level | Meaning | Example |
|-------|---------|---------|
| **Critical** | Interactive element has no hover/focus state, or colors clash across states | A danger button with a success-colored hover |
| **High** | Component defines own button/interactive colors bypassing global utilities | Custom `.my-btn-primary` with hardcoded colors |
| **Medium** | Hardcoded color that should be a variable, typography off-hierarchy | `color: #60a5fa` instead of `var(--color-accent)` |
| **Low** | Minor inconsistency in radius, transition values, spacing | `border-radius: 8px` when system uses `6px` |
| **Info** | Best practice not followed but visually acceptable | Missing transition on a low-priority element |

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Skill not found when typing `/style-audit` | Ensure `SKILL.md` is at `~/.claude/skills/style-audit/SKILL.md` and restart Claude Code |
| "Agent Teams not enabled" error | Add `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS: "1"` to `~/.claude/settings.json` and restart |
| Too many findings | Narrow scope (`Scope: src/components/`) or raise threshold (`Severity threshold: high`) |
| Auditors don't know my design system | Ensure you have a style guide doc or CSS variables file; the team lead will generate a style guide if none exists |
| Fix failed verification | Automatically deferred — check final report for details |
| Want to undo all changes | Run `git reset --hard style-audit/checkpoint-...` (tag shown in the report) |

## License

MIT License. See [LICENSE](LICENSE) for details.
