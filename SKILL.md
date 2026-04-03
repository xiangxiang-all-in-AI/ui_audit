---
name: ui-audit
description: >
  Visual design audit skill for reviewing UI mockups, design files, and visual assets.
  Systematically evaluate visual hierarchy, color system, typography, icon consistency,
  whitespace, layout grid, Gestalt principles, depth/shadow, interactive element states,
  and navigation structure. TRIGGER when: user says "审计设计稿", "审查设计",
  "审查视觉稿", "UI audit", "design audit", "visual audit", or asks to review/audit
  any UI design, mockup, or visual asset.
---

# UI Visual Design Audit

Perform a structured visual design audit across 10 dimensions. Load the full checklist from [references/checklist.md](references/checklist.md) before starting.

## Audit Process

1. **Receive input** — screenshot, design file, URL, or description of the design to audit
2. **Read checklist** — load `references/checklist.md` for the complete evaluation criteria
3. **Systematic review** — evaluate the design against all 10 dimensions:
   - Visual Hierarchy & Weight
   - Color System
   - Typography
   - Icon System
   - Whitespace & Density
   - Layout & Grid
   - Gestalt Principles
   - Depth & Shadow
   - Interactive Elements
   - Navigation & Structure
4. **Rate each issue** — Critical / Major / Minor / Suggestion
5. **Deliver report** — structured findings with actionable recommendations

## Output Format

For each dimension, report:

```
### [Dimension Name]
**Score**: Pass / Needs Improvement / Fail
**Findings**:
- [Issue description] — [Severity] — [Recommendation]
```

End with a summary table and top 3 priority fixes.

## Guidelines

- Be specific: reference exact elements, colors, sizes, spacing values
- Provide before/after recommendations where possible
- Consider both desktop and mobile contexts
- Evaluate accessibility (contrast ratios, touch targets)
- Balance critique with acknowledgment of what works well
- Use Chinese for all audit output per user preference
