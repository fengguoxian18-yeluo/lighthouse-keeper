# Lighthouse Keeper

**One beam of light. Seventy-five seconds. Bring every ship home through the storm.**

Lighthouse Keeper is a one-button mini game set on a snowy night at sea, built for the Cloud9 x JetBrains Hackathon (Category 3: Event Mini Game).

- Play in your browser: https://fengguoxian18-yeluo.github.io/lighthouse-keeper/
- Demo video (42 seconds, English captions): https://youtu.be/31HuYnEFICs
- Source code: https://github.com/fengguoxian18-yeluo/lighthouse-keeper

## How to play

Ships sail blind toward the harbor from the right side of the screen. You are the keeper:

1. **Move your mouse, drag a finger, or tap the arrow keys** to swing the lighthouse beam.
2. Hold the light on a ship for about 1.15 seconds. Its guidance meter fills, the bow lamp turns green, and its course locks in.
3. A guided ship docks safely and scores **100 points plus the seconds remaining** — save it earlier for a higher score.
4. **Rocks block the beam** and cast real shadows. A ship hidden behind a reef cannot be guided until it sails clear, so sometimes you must abandon a blocked ship for a clearer one.
5. An unguided ship that hits the shore or a reef counts as lost. **Lose three ships**, or reach the **75-second** limit, and the night ends.
6. Difficulty ramps up as the storm builds: ships get faster, arrive in pairs, the fog thickens, and the beam narrows.

One round lasts 75 seconds, the rules fit in one sentence, and the game runs in any browser — made for an event booth where visitors walk up, play one round, and hand it to the next person. It has a start screen, a score HUD, an end screen with a verdict, and instant replay.

## How it was built

The whole game is a single self-contained HTML file (`index.html`):

- **Canvas 2D** draws everything you see — night sky, moon, waves, snow, fog, the beam, and reef shadows (computed with segment–circle intersection, so rocks genuinely occlude the light). No image assets.
- **WebAudio** synthesizes everything you hear — wind, ship horns, guidance chimes, docking and wreck sounds. No audio files.
- No backend, no dependencies, no paid assets. Double-click the file or serve it from any static host. It adapts to the window and supports touch.

## JetBrains tools used

After the free All Products Pack / AI Ultimate trial codes ran out (Devpost confirmed this by email on 2026-12-30), the final debugging pass was done with **IntelliJ IDEA 2026.3.2's free core tier** (no account or trial needed).

In IDEA we opened the `game/` project, inspected the input handling, and found a real bug: once the mouse had moved, `pointer.active` stayed true forever, so the update loop kept resetting the beam target from the pointer and arrow-key control was effectively overridden. Using IDEA's find-and-replace, we fixed the keydown handler so pressing an arrow key hands control to the keyboard (`pointer.active = false`), with pointer control resuming on the next mouse move. The fix was verified with an automated browser test: pointer state flips correctly, the beam sweeps +0.82 rad while the key is held, and there are zero console errors.

Screenshots of the project open in IDEA, the debugging step, and the game running after the fix are in `jetbrains-evidence/`, and the IDE-generated `.idea/` folder is committed as supporting evidence.

## Testing instructions

1. Open the playable link above (or open `index.html` in any modern browser).
2. Click the start button.
3. Move the mouse left and right to swing the beam; hold it on an incoming ship until its bow lamp turns green.
4. Try the arrow keys after moving the mouse — keyboard control should take over, and moving the mouse again should hand control back.
5. Watch for ships behind rocks: the beam cannot reach them until they sail clear.

## License

MIT — see `LICENSE`.
