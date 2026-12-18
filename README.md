# Human Voice

A skill that makes captions, posts, emails and messages read like a person wrote them.

Instead of asking a model to "humanize this text", which usually stays robotic, the skill removes the known signs of AI writing catalogued in Wikipedia's "Signs of AI writing" guide: em dashes everywhere, AI vocabulary like delve and tapestry and crucial, contrast formulas like "it's not X, it's Y", and the rule of three.

## Versions

- `muse/` is the Muse version, with `SKILL.md` and `skill.yaml`.
- `claude/` is the Claude version, a single `SKILL.md` with name and description frontmatter. Copy the `claude` folder into your Claude skills directory and rename it to `human-voice`.

## Example

Before: "In today's fast-paced digital landscape, our tool is not just a planner, it's a crucial companion that helps you delve into your tasks, boost productivity, and unlock your full potential — seamlessly."

After: "I built this planner because my to-do list kept growing faster than I could clear it. It shows the three things that matter today and hides the rest."
