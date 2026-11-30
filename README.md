# Shuapao Firecracker Series Agent

A universal production agent for short firecracker videos.

**The formula:** a hand shows a weird-shaped firecracker, throws it exactly once, it explodes on landing, white smoke follows. Every episode changes the scene and the prop shape.

**What makes this agent different:** it carries the full negative-prompt block and the explosion-logic rules, so no dispatch has to guess them again:

- **One throw only.** Display and throw are one continuous action. After the throw the hand is empty and the prop never reappears.
- **One explosion only**, on impact, never a second blast.
- **The explosion must make physical sense.** Fire expands from the landing point on the ground, random in colour and shape but always logical — never a symmetrical mushroom cloud, never a vertical smoke column, never a fireball floating in mid-air.
- **Destruction must be logical.** Nearby objects are pushed away from the blast centre; a vehicle beside the blast is knocked over and its parts scatter outward.
- **The prop disappears completely.** No intact prop or fragment left on the ground.
- **Fixed camera** except for the hard shake at the explosion instant. No music, no narration, no subtitles, no readable text or licence plates.

## Files

- `SKILL.md` — the full agent: episode shape, throw rule, explosion logic, negative prompts, QC checklist, workflow.
- `NEGATIVE_PROMPTS.md` — the negative-prompt block, standalone, ready to paste into any dispatch.
- `templates/prompt_template.md` — the fill-in-the-blanks dispatch prompt.

## Usage

1. Supply a scene photo and a prop shape (or a random pick).
2. Fill in the prompt template, paste the negative block unchanged, dispatch.
3. QC the return by watching the full video: count the throws (exactly one), count the explosions (exactly one), check the prop is gone, check the fire is random but logical, check the destruction.
4. Report defects with frame evidence; reshoot only when the user says so.
