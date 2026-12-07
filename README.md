# Paragon City v1.5.0 (static build)

Mobile-first superhero open-world PWA (Vite + three.js). Upload the contents of this folder as-is to any static host (e.g. the GitHub Pages repo root). All paths are relative.

- `.nojekyll` stops GitHub Pages from running Jekyll on the files.
- `sw.js` caches the game for offline play under cache name `paragon-v1-5` (including the character models in `models/`); older caches are deleted on activate.
- Saves live in localStorage key `herocity.save` and are untouched by this update. Existing heroes keep their progress and can use DASH and HEAT VISION right away.

v1.5: six new bonus powers shared by every power set — DASH and HEAT VISION from level 1, THUNDERCLAP at 3, BARRIER at 4, STORM CALL at 5 and CYCLONE at 6. One new button beside Slam: tap to fire, hold or swipe to pick a power from a small fan. The skill tree has a new row (Power Surge, Recharge, Prodigy). This build also includes the Superman-style legs-together flight pose, the fix that keeps the hero above the ground and roofs while flying low, and a cape that sits on the shoulders and upper back instead of floating off them.

Credits: character models and animations by Quaternius (quaternius.com), CC0 1.0 (public domain). See `models/CREDITS.txt`.

v1.4: the hero, bosses, and nearby civilians, cops and gangs now use artist-made rigged characters (Quaternius Universal Base Characters) with motion-captured-style animation clips (Quaternius Universal Animation Library 1 & 2). The costume system (colours, cowl/domino/helmet/none masks, emblem, cloth-sim cape), civilian clothing, hair and skin tones are applied in-game on top of these models. About 1.9 MB of models load in the background and are cached for offline play.

v1.4.1: calmer, heavier cape (no flipping or snapping when running, sprinting, turning, flying or landing) and natural hands (fingers together and gently curled at idle and run, a tight fist with the thumb across on punches and flight).

v1.4.2: flight pose is Superman-style — legs together and almost straight, feet together and toes pointed (a tiny knee bend and a slight sway). Hover legs are closer together and relaxed, not splayed.

v1.2: rooftop collision now matches the visual roof, so the hero stands on the surface instead of neck-deep in it. Roofs have real materials (membrane, gravel, or tar, with seams and drains). On Ultra (and, at shorter range, High) the hero, civilians, gangs, cops, bosses, and cars use higher-detail near-LOD models: a more sculpted suit with better hands, boots and cape; varied civilian clothing and hair; cop and gang gear; dedicated Voltage (electric) and Ironhull (armoured) bosses; and several real car body styles including police cars and taxis. Medium and Low stay close to v1.1 cost.

v1.1: detailed building facades (recessed windows, sills, fire escapes, fins, stone/curtain-wall materials, lit storefronts, rooftop AC/vents/bulkheads), sculpted hero and NPC models, curbs/benches/hydrants/trash cans/bollards, detailed asphalt and sidewalks, leafier trees, drifting clouds, better water, optional Ultra graphics preset, fixed bottom-left joystick, compact tutorial hints.
