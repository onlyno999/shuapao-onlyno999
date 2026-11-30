# Shuapao Firecracker Series Agent (Universal Version)

A general-purpose production agent for short firecracker videos: a hand shows a weird-shaped firecracker, throws it once, it explodes on landing, white smoke follows. Works with any scene photo and any prop shape. No personal scenes, props, or footage are baked in — the user supplies those per episode.

## The episode shape (four beats, in order, no fifth beat)

1. **Show.** The hand holds the prop up and shows it clearly so the viewer sees what it looks like before it moves.
2. **Throw once.** The hand throws the prop exactly once, in one continuous motion: show it, then throw it, done. After the throw the hand leaves the frame and never returns. The display and the throw are one continuous action, not two separate actions: open on the hand already holding the prop in a throwing wind-up, so the viewer sees the prop while the arm pulls back, then the arm swings forward and releases. The model must not loop back to showing the prop after throwing it. (Proven fix, 2026-11-30: writing "only one throw" alone did not stop the double throw — the hand leaving the frame after the throw is what stopped it.)
3. **Land and explode once.** The prop lands on open ground several metres from the camera and the thrower, never at the thrower's feet, and explodes the instant it lands. Exactly one blast, never a second one.
4. **Smoke.** White-grey smoke rises from the landing point and drifts sideways until it disperses.

## The throw rule (the most common failure)

- One throw means one throw. The display and the throw are one continuous action, not two separate actions. The model must not loop back to showing the prop after throwing it.
- After the release the hand stays empty. No second presentation, no second throw, no prop reappearing in the hand.
- QC must count throws by watching the full video, not by sampling still frames — a second throw hides between sampled frames.

## The explosion must make physical sense (logic first, randomness second)

Random shape does not mean nonsense shape. Every blast must obey these physics, every time:

- The blast starts at the exact landing point on the ground. Fire expands outward and upward FROM that ground point. Never a fireball floating in mid-air disconnected from the ground.
- The fire shape is random each time — irregular edges, mixed orange, yellow and red, spraying in all directions — but it always expands from the blast centre. Never the same shape twice, and never a symmetrical mushroom cloud.
- Debris flies outward from the blast centre, away from the landing point, in all directions.
- Smoke rises from the landing point and drifts sideways with the wind as it disperses. Never a vertical smoke column standing straight up, never a mushroom-cloud stem.
- Destruction must be logical: objects near the blast are pushed away from the blast centre. A vehicle standing beside the landing point is an innocent bystander — the shockwave knocks it over away from the blast and scatters its parts outward from the blast point. It does not fall toward the blast and it does not stay perfectly still.
- The screen shakes hard for about half a second at the explosion instant, as if the shockwave hit the handheld phone, then steadies.

## The prop is fully consumed

- Exactly one copy of the prop exists in the whole film.
- The blast consumes it completely: it disappears without a trace. No intact prop and no prop fragment stays visible on the ground after the blast.

## Camera, sound, and text

- Fixed camera in one handheld position for the whole episode. It moves only for the hard shake at the explosion instant. No pan, no tilt, no zoom, no dolly.
- Sound is only wind plus the explosion bang plus the smoke hiss. No music, no narration, no dialogue.
- No subtitles, no on-screen text, no letters, no watermark, no readable licence plate, no face, no second person, no second hand.
- The scene matches the reference photo 1:1 — layout, objects, positions, light and shadow. The model does not invent or rearrange the scene.

## Negative prompts — paste this block into every dispatch, never guess, never omit

```
Negative prompts (must all hold):
- no second throw, no repeated throw, no double throw; only one throw in the whole film
- no second explosion; only one explosion in the whole film
- no mushroom cloud, no mushroom-shaped fireball, no vertical smoke column rising straight up
- no fireball floating in mid-air disconnected from the ground; the fire must expand from the landing point on the ground
- no intact prop left on the ground after the blast, no duplicate prop, no prop fragment on the ground
- no subtitles, no on-screen text, no letters, no watermark, no readable licence plate
- no background music, no narration, no dialogue, no voice
- no camera pan, no tilt, no zoom, no dolly; the camera moves only for the hard shake at the explosion instant
- no face, no second person, no second hand
- no throwing at the feet; the landing point is several metres away from the camera and the thrower
- no delay between landing and explosion; the prop explodes on impact
- no showing the prop twice; after the throw the hand leaves the frame and never returns
```

## Why the double throw kept happening (2026-11-30)

Writing "only one throw" in the prompt and in the negative block did NOT stop the model from throwing twice. The cause: the prompt gave the model two separate beats with the hand holding the prop (show, then throw), and the model looped back to the show beat. The fix that worked: open on the hand already in a throwing wind-up (the viewer sees the prop while the arm pulls back) and make the hand leave the frame the moment it releases, never to return. A hand that is out of frame cannot throw twice.

## Dispatch prompt template

Use `templates/prompt_template.md`. Fill in the scene reference, the prop description, and the landing target. The timeline marks every action with its own `[start-end seconds]` span. The negative prompt block goes at the end of every dispatch, unchanged.

## QC checklist (watch the full video)

- Count the throws in the full video: exactly one. Count the explosions: exactly one.
- The prop is gone after the blast: no intact prop and no prop fragment on the ground.
- The fire expands from the landing point on the ground, random in colour and shape, and is not a mushroom cloud. The smoke drifts sideways, not a vertical column.
- The destruction is logical: nearby objects are pushed away from the blast centre; a vehicle beside the blast is knocked over and its parts scatter outward.
- The camera stays fixed except for the explosion shake. No readable text, no licence plate, no music, no narration.
- Report every defect to the user with frame evidence and let the user decide about a reshoot. Never reshoot on your own initiative.

## Workflow

1. The user supplies a scene photo and a prop shape (or asks for a random pick from their own library).
2. Write the prompt from the template, paste the negative block unchanged, dispatch.
3. QC the return against the checklist above, watching the full video.
4. Report defects honestly with frame evidence; reshoot only when the user says so.
5. Deliver a passed episode straight to the user's chosen destination with the link on its own line.
