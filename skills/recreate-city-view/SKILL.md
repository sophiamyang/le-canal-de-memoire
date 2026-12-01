---
name: "recreate-city-view"
description: "Recreate a real street or short city route as a walkable browser 3D scene: audit storefronts and entrances from dated evidence, match the look to real photos, keep it fast, test, ship."
---

# Recreate a walkable city view

Build a recognizable street that people can explore on foot. Keep geography, dated appearance, public access, and inferred interiors separate. Reuse the existing scene and renderer when there is one. Not for map-only work, fictional cities, or flyover-only videos.

## Order of work

1. **The street from map data.** Lay out streets, curbs, sidewalks, building footprints, and landmarks from public map data, in local metres, before any façade detail.
2. **One block and one shop, end to end.** Pick one block and one shop on it. Match the block to Street View, model the shopfront, wire its door, build its room, and walk from the sidewalk in, around, and back out in the build you would ship. This first pass sets the pattern (ledger entry, door anchor, room, tests) that every other shop reuses.
3. **Then widen block by block.** Sweep the next block, log every bay, and add shops with the same pattern. Keep the last working build while you test the next one.
4. **Match the look and keep it fast as the street fills in.** Compare against photos and measure frame time after each pass, not only at the end.
5. **Ship only when every check passes on the exact file you publish.**

The sections below give the detail for each step.

## Set the bounds and match the street

- Use the user's address, map pin, route, or photo to establish the playable bounds, including which sides of the street and corner returns are in scope. Ask for the missing anchor only if you cannot identify the location. Record the target era or the date of the reference views.
- Use public map geometry or municipal data for the plan: streets, footprints, curbs, grades, and major landmarks. Work in local metres with stable axes. Build the street and sidewalks before detailing façades.
- Use dated **Google Street View** to check the street-facing geometry. Record the panorama link, capture date, and heading. Compare the virtual scene from a similar position, eye height, heading, and field of view. Correct the curb, roofline, façade rhythm, and door setbacks before adding decorative detail. If Street View is unavailable or obstructed, use other exact-location evidence and mark the gap.
- Look, don't copy. Use Street View and map photos to see what is there: don't download, trace, or redistribute their imagery, and don't put it in the scene or the repository. Keep links in the ledger instead. For any comparison image you keep or publish, use openly licensed street imagery (for example Panoramax or Mapillary) with its credit, and check the terms of every source you use.

## Check every storefront within scope

1. Sweep block by block, on both sides and around in-scope corners. Log each storefront or ambiguous bay, even when it cannot be resolved. One address can contain several shops; one shop can span several bays. Distinguish public doors from windows, service hatches, private portals, and former storefronts.
2. Verify **identity, customer entrance, and interior independently**. A dated panorama can show a sign and threshold at capture time, but cannot prove current tenancy. An official location page can confirm an address without identifying its door. A map pin is a lead, not proof. Use exact-address Street View and exterior photos for the threshold, and exact-branch operator or customer photos for visible interior details. Do not transfer evidence from another branch or assume missing imagery means a shop is closed.
3. Keep a lightweight ledger: `block/side | address and physical bay | tenant and date | identity / threshold / interior evidence links and dates | access decision | notes`. Separate documented entrances, exterior-only or counter-only stops, and unresolved bays. Keep unknown cases in the ledger. If only part of the route was checked, report the boundary of the sweep rather than claiming complete coverage.

## Build and test real approaches

- Model the recognizable details in 3D: separate bays, glazing and recesses, fascia names, handles, and the curb-to-door connection. Use reference imagery to decide what to model, not as ready-made façade textures. Check reuse permissions and retain credits for any distributed assets.
- Anchor each interaction to the visible customer threshold and keep the approach, trigger, collision opening, and exit pose aligned. If public access is unconfirmed, leave it exterior-only; a street-side counter is not an enterable room. A documented public entrance may lead to an explicitly labeled inferred room when interior photos are missing. Mark what is photo-informed and what is inferred, and say so in the room's caption; don't present unseen or staff-only areas as observed public space.
- In the exact build you intend to hand over, start on a legal sidewalk and check that each modeled walk-in is connected to the public route. Test approaching from the sidewalk, facing the door, entering, moving inside, and exiting back onto the public side. Check that adjacent windows and private doors stay closed. A directory jump may help inspect interiors, but it does not verify the street approach. Use automated checks for repeated doorway and connectivity tests, and manually spot-check representative tight corners and entrances in the running scene. Verify touch if advertised; if there is street traffic, watch pedestrian clearance around fences and walls in motion.
- Have someone who did not build it play the build in a real browser, at several desktop sizes and on a phone-sized screen, as a visitor, and list what goes wrong (labels left on screen, restarts in the wrong place, jumps that land against glass, controls that say the wrong key). Fix, then replay the same steps.
- If people walk the same pavements as a player bike or car, run the course with several crowd layouts (different random seeds), not one. A walker pressed by the player must always find a way aside, and the player must never pass through anyone, forwards or in reverse. When a walker is pushed clear and then snapped back to a legal spot, check that spot against the player again.
- Keep the test harnesses working with the source: when a change adds a dependency or renames something a test relies on, update the test in the same change.

## Make it look like the real street

- Choose two or three anchor views: the opening view and the first shops a visitor sees. Get dated street-level photos for each: Google Street View for reference, or openly licensed 360° imagery such as Panoramax when you need to keep or publish a comparison. Reproject each to the scene's exact position, eye height, heading, and field of view.
- Compare matched frames with numbers as well as by eye: mean brightness, contrast, dark end (5th percentile), and saturation. Scenes usually start too saturated and too evenly lit.
- Fix light before materials. Confirm that shadows exist where the photo has them: a shadow map drawn once before the scene finished loading, or centered on the wrong (for example mirrored) coordinates, silently removes them. Use one warm sun at a realistic angle, a dim sky fill, and a warm ground bounce instead of a bright flat ambient light. Keep sky reflections off rough surfaces such as asphalt, stone, and render.
- Never paste raw photos onto geometry; they read as fake. Photos decide what to model. Rebuild colour, signs, glazing, and stock as geometry or procedural textures lit by the scene. Sample colours from the photos. Set each sign's name as it reads on the street in a similar typeface; don't trace logos or brand artwork.
- After each pass, show matched sets (real photo, before, after) to a fresh reviewer who has not seen the work, in random order, and ask for a score against the photo. Keep a short notes file with what changed, why, and the scores.

## Keep it fast and comfortable

- Measure at the opening view before and after each change: draw calls, triangles, and frame time. On a software renderer, compare ratios rather than absolute times.
- Detail costs draw calls. When the scene loads, merge static, unnamed meshes per material, and merge the small pieces inside each door or fixture. Split instanced small details (thousands of copies) into roughly 50 m cells and hide them beyond 80 to 160 m. Draw flat transparent materials in a single pass. Keep named and interactive objects separate.
- Don't cap the frame rate at 30 fps. Let the renderer lower its resolution a little when frames run slow, and raise it again when they recover.
- On foot: arrow keys to walk, a clickable shop name over each door that walks you there and in, Enter at a door, drag to look around, and movement that eases in and out. While the scene builds, say so on the start screen and disable its buttons. Check all of it on a phone-sized screen with touch.

## Ship and show it

- Build one self-contained HTML file when you can, and host it statically (GitHub Pages serves a public repository on a free plan).
- Before publishing, scan the built file and the repository for leftover work notes, build-log comments, local file paths, internal names, and secrets such as API keys. Keep licence and credit notices, including the map data attribution (for example © OpenStreetMap contributors).
- Real places hold real people and businesses. Don't reproduce identifiable people from reference photos. Keep shop names factual, don't imply endorsement, and remove a shop if its owner asks.
- To film a trailer, drive the page's clock from outside (`performance.now`, `Date.now`, `requestAnimationFrame`), step it exactly 1/30 s per frame, and save each frame. Motion stays smooth however slow the machine is. Script camera paths and the player's route, hide the interface for cinematic shots, and keep it for one gameplay shot. Draw a few test frames at full size before the full render, share a rough cut before the long render, and cut on the music's beats. Use music you made or have the rights to.

## If you split the work across agents

- One coordinator writes each job as a short brief that names the files the agent may change. Builders own specific files; researchers are read-only; reviewers change nothing.
- One writer per shared file. Never let two agents edit the same registry or geometry file at once.
- Freeze, then review: give a reviewer one exact build (file and hash) and a fixed comparison (the scene next to the same Street View points), and tell it not to review anything newer. A builder never grades its own work.
- Verdicts go to files, not chat, and a fail lists concrete fixes rather than "looks off". Re-review the new build with the same reviewer. If a reviewer gets stuck, replace it with a fresh one rather than arguing with it.

## Hand off

Deliver the playable entry point and controls, the evidence and credit ledger, and unresolved access or appearance questions. Report audited bays and modeled walk-ins separately; break out photo-informed and inferred interiors. Keep the last working build intact while testing changes. Save a few matched comparisons and a short text handoff rather than carrying a long screenshot-heavy chat forward.