# MikuStage look mechanics

## Natural motion

MikuStage is a humanoid pixel character, so gaze direction is led by both teal eyes, then reinforced by a restrained head and neck turn and a small upper-body follow-through. The feet, lower legs, and practical body baseline remain anchored. The whole sprite must never rotate, skew, or rock to fake direction.

Her headset and rectangular hair modules are rigid worn parts and follow the head exactly. The two very long twin tails stay attached to those modules; their roots follow the head while the lower lengths lag by a small, even amount. They must never detach, swap sides, cross frame boundaries, or change length. The necktie and detached sleeves follow the upper body without becoming independent components. The visible red 01 shoulder marking and asymmetric costume construction remain on the correct anatomical side instead of being mirrored.

## Cardinal pose families

- 000 up: pupils and upper eyelids aim upward; chin lifts slightly; crown and bangs reveal the upward head pitch; upper torso remains nearly front-facing; twin-tail roots rise subtly and lower lengths lag downward.
- 090 screen-right: pupils and nose tip move to the viewer's right of the head center; head and neck yaw right; more of the character's screen-left cheek and correct costume side becomes visible; the rightward tail root leads while both tail lengths trail smoothly.
- 180 down: pupils and eyelids aim downward; chin lowers toward the tie; bangs cover slightly more forehead; shoulders follow minimally; tail roots dip while the long lengths remain attached and grounded by the stable body baseline.
- 270 screen-left: pupils and nose tip move to the viewer's left of the head center; head and neck yaw left; more of the character's screen-right cheek and correct costume side becomes visible; the leftward tail root leads while both tail lengths trail smoothly. This pose must unmistakably oppose 090 at normal pet size.

## Motion budget

Each 22.5-degree step changes the pupils, eyelids, nose/head direction, neck, and upper torso by roughly one equal visual increment. Feet and lower-body center stay fixed. Twin-tail roots follow the head in the same increment and their lower lengths lag by no more than one neighboring step. Adjacent directions must not introduce a scale jump, baseline jump, side swap, sudden tail crossing, facial proportion change, or costume mirroring. The 157.5 to 180 and 337.5 to 000 boundaries receive the same motion budget as every other adjacent pair.

## Identity constraints

Preserve the canonical face, large teal eyes, headset microphone, cyan-teal twin tails, black-and-magenta hair modules, gray-white blouse, teal tie, black pleated skirt, detached sleeves, thigh-high stockings, boots, and visible-angle red 01 marking. Gaze changes may reshape eyes and eyelids and turn the head, but must not replace the eyes, stretch the skull, alter facial spacing, add props or symbols, or make any pose read as neutral/front-facing.
