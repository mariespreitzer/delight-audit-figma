---
name: delight-audit
description: "Use when auditing a Figma file or frame for emotional quality. Evaluates every screen against three delight dimensions — unexpected joy, earned satisfaction, and emotional resonance — then outputs a per-screen audit with flagged flat moments and specific upgrade opportunities. Do NOT use for accessibility audits, design system compliance, or general UX critique."
---

# delight-audit

Audit a Figma design for emotional quality. Most interfaces are competent. This skill finds the ones that feel — and fixes the ones that don't.

## What This Skill Does

Reads a Figma file and evaluates every screen against three delight dimensions. For each screen it identifies:
- **Moments that already sing** — preserve these deliberately
- **Flat moments** — functionally correct but emotionally inert, with specific upgrade suggestions

Output is a structured audit report: a per-screen table and a prioritised list of delight opportunities.

## The Three Dimensions

Every screen is evaluated against these three criteria:

| Dimension | Question |
|---|---|
| **Unexpected joy** | Does anything surprise the user in a good way? A moment they didn't expect that makes them feel seen, delighted, or rewarded? |
| **Earned satisfaction** | Does completing an action feel rewarding? Is there a payoff proportional to the effort? |
| **Emotional resonance** | Does the screen feel alive? Does it have a point of view — or does it just exist? |

Each dimension is scored:
- ✓ Present and effective
- △ Present but weak or incomplete
- ✗ Absent — opportunity to add

## Prerequisites

- Figma MCP server connected
- A Figma file URL or specific frame URL to audit

## Required Workflow

### Step 1 — Read the file

Call `get_metadata` to understand the file structure: page names, frame count, frame names.

```
get_metadata(fileKey)
```

Use the response to build a list of top-level frames to audit. If the user specified a particular frame or page, scope to that.

### Step 2 — Get design context for each frame

For each frame, call `get_design_context` to understand the layout, components, copy, and interaction patterns in use.

```
get_design_context(fileKey, nodeId)
```

Note: what copy is used, what actions are available, what states are shown, what components are present.

### Step 3 — Screenshot each frame

Call `get_screenshot` for each frame to see the visual execution.

```
get_screenshot(fileKey, nodeId)
```

Use the screenshot alongside the design context to assess visual tone, motion implied by the layout, and emotional weight.

### Step 4 — Evaluate against the three dimensions

For each screen, score all three dimensions (✓ / △ / ✗) and write:
- A one-line observation for each dimension
- For any △ or ✗: a specific, actionable upgrade suggestion

Keep suggestions concrete and implementable — not "add more delight" but "add a confetti micro-animation on the success state that runs once and doesn't repeat."

### Step 5 — Identify patterns across the file

After auditing all screens, look for:
- **Recurring flat moments** — the same emotional gap appearing across multiple screens (e.g. every empty state is purely utilitarian)
- **Delight debt** — high-traffic screens that are below the emotional standard of lower-traffic ones
- **Moments that already sing** — call these out explicitly so they are protected in future design iterations

### Step 6 — Output the audit report

Structure the output as follows:

```
# Delight Audit — [File Name]

## Per-Screen Audit

### [Screen Name]
| Dimension | Score | Observation |
|---|---|---|
| Unexpected joy | ✗ | No moment of surprise or delight on this screen |
| Earned satisfaction | △ | Progress indicator exists but disappears abruptly — no payoff |
| Emotional resonance | ✓ | Warm copy tone lands well, has a point of view |

**Opportunity:** Add a micro-animation on order confirmation — small, earned, joyful. Runs once, doesn't repeat.

---

[repeat for each screen]

## Patterns

**Recurring gaps:** [observation]
**Delight debt:** [highest-traffic screens that need the most attention]
**Protect these:** [moments already working — do not redesign away]

## Prioritised Opportunities

1. [Highest impact / easiest to implement]
2. ...
```

## Output Tone

Write the audit in a direct, human voice. Observations should feel like notes from a sharp colleague who cares about the work — not a rubric from a consultant. Avoid jargon. Be specific. Be honest about what's flat without being unkind about it.
