# IgnitionAI Skills

Codex skills maintained by IgnitionAI.

## Available Skills

### [oneshot](oneshot/SKILL.md)

Give `$oneshot` a change request. It runs these five skills in order.

| Step | What it does |
| --- | --- |
| [`$analyze`](analyze/SKILL.md) | Inspects current behavior and defines measurable acceptance criteria without changing files. |
| [`$plan`](plan/SKILL.md) | Turns the analysis into an implementation plan and opens a GitHub issue when needed and authorized. |
| [`$implement`](implement/SKILL.md) | Applies the plan, runs tests and commits the changes on the current branch. |
| [`$code-review`](code-review/SKILL.md) | Checks the diff against both repository standards and the original requirements. |
| [`$verify`](verify/SKILL.md) | Collects evidence for each acceptance criterion and reports anything it could not verify. |

If the workflow opens an issue, it closes it only after every criterion passes verification.

```text
$oneshot Fix the CSV export so it includes only filtered rows. Add a regression test for an empty result.
```

Use `$oneshot -a` or `$oneshot auto` to let the agent make reversible decisions without pausing.
Irreversible actions and missing permissions still require your input.

### app-architect-brainstorm

Collaborative application architecture design through Socratic brainstorming.
This skill produces architecture specifications and diagrams only: domain models,
database diagrams, layered architecture blueprints, stack decision records,
API contracts, ADRs, and validation checklists.

### web-3d-expert

Design, build, debug, and optimize interactive web 3D experiences with Three.js,
React Three Fiber, GLSL, and WebGPU/TSL. Includes practical references distilled
from the 21 WebGPU/TSL lessons of Bruno Simon's Three.js Journey, with source
attribution, production considerations, and an original browser validation lab.
Course transcripts, videos, and project assets are not included.

See [the skill](web-3d-expert/SKILL.md) and
[validation evidence](web-3d-expert/references/validation-evidence.md).

### design-with-references

Create or refine landing pages and web interfaces using visual references,
a coherent design direction, and targeted UI polish. Includes desktop/mobile
render inspection when available, while preserving existing design systems.

See [the skill](design-with-references/SKILL.md).

## Installation

Install `oneshot` and all five dependencies together. If you already have some of them, omit their names from `--path`.

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo IgnitionAI/skills --path oneshot analyze plan implement code-review verify
```

To install the architecture skill:

```bash
python /path/to/install-skill-from-github.py --repo IgnitionAI/skills --path app-architect-brainstorm
```

To install the web 3D skill:

```bash
python /path/to/install-skill-from-github.py --repo IgnitionAI/skills --path web-3d-expert
```

To install the visual design skill:

```bash
python /path/to/install-skill-from-github.py --repo IgnitionAI/skills --path design-with-references
```

After installation, restart Codex to pick up the skill.
