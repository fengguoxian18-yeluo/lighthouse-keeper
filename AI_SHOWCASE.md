# Tell Your AI Story — Bonus Prize Draft (not submitted)

> Bonus prize: Best AI-Powered Workflow Story ($1,000). Draft written 2026-12-30.
> Honest account of how Lighthouse Keeper was actually built with Muse (Meta's
> personal AI agent). Submit alongside the main Category 3 entry after feng confirms.

## Story (English, ready to paste / adapt)

**One Rule, One Beam: Building Lighthouse Keeper with an AI Agent**

I am an independent creator, not a professional game developer. When I entered the
Cloud9 x JetBrains hackathon, I gave my AI agent, Muse, one standing rule that
shapes everything we build together: never pay to start. No entry fees, no deposits,
no paid credits — if a tool or contest asks for money up front, we walk away. That
rule is why this game exists the way it does: one self-contained HTML file, zero
dependencies, zero paid assets, every pixel drawn in code and every sound synthesized
live with WebAudio.

The workflow was a conversation, not a prompt-and-pray. I picked the concept —
a lighthouse keeper guiding ships through a blizzard — from three options Muse
prototyped on paper. Muse built the first playable version: a rotating beam, reef
shadows computed with real segment–circle occlusion so rocks genuinely block the
light, guidance charge that decays when a ship leaves the beam, and a 75-second
round tuned for an event booth. Then I played it and gave the most useful feedback
of the whole project: "Too easy. Make it harder." Muse rebalanced the difficulty
curve — ship speed roughly doubling over the round, double-ship waves after 40
seconds, a narrower beam, thicker fog — while keeping the first 15 seconds gentle
for first-time booth players, and verified the result with automated playtests in a
headless browser, checking frame by frame that ships could still be saved and that
the console stayed error-free.

Where AI helped most was iteration speed and verification: every change was
playtested, screenshotted, and measured before I saw it, so my time went into
judgment calls — concept, difficulty, what feels fair — instead of boilerplate.
Where I stayed in charge was everything with consequences: I confirmed the concept,
the difficulty, the public repository, and the demo upload before anything went
live, and nothing was submitted without my explicit go-ahead.

When the free JetBrains trial codes ran out before ours arrived, we did not stop:
we switched to a JetBrains IDE's free tier, opened the project, and used it for a
final debugging pass — including fixing a real input bug where arrow-key beam
control fought with the mouse pointer. That, honestly, is the workflow in miniature:
the AI does the heavy lifting and the checking, I make the calls, and the rule
"never pay to start" keeps the whole thing honest.

## Short version (~100 words, if the form is tight)

I built Lighthouse Keeper with Muse, my AI agent, under one standing rule: never
pay to start. I chose the concept and judged the feel ("too easy — make it
harder"); Muse wrote the single-file Canvas/WebAudio game, rebalanced the
difficulty curve, and verified every iteration with automated playtests and
screenshots. When the free JetBrains trial codes ran out, we finished with a
JetBrains IDE's free tier, debugging a real arrow-key input bug in the final pass.
AI did the lifting and checking; I made every decision that had consequences.

## JetBrains IDE session detail (added 2026-12-30, for the bonus-prize criteria)

The bonus prize asks how clearly the entry shows use of a JetBrains IDE, so here
is the concrete session, honestly scoped: the game itself was built in
conversation with Muse first; the JetBrains IDE pass was the final debugging
and verification stage, not the whole build. When the free All Products Pack /
AI Ultimate trial codes ran out (Devpost confirmed this by email on
2026-12-30), we checked the free options. WebStorm's free non-commercial
edition requires signing in with a JetBrains Account to activate, and its
non-commercial licence defines commercial use to include use directed toward
monetary compensation — a poor fit for debugging a cash-prize hackathon entry.
So we used IntelliJ IDEA 2026.3.2's free core instead: downloaded from
JetBrains' official channel, checksum-verified, opened the `game/` project with
no account, no trial, and no payment. In the IDE we inspected the input
handling and found a real bug: after moving the mouse, `pointer.active` stayed
true forever, so every frame reset the beam target from the pointer and
arrow-key control was effectively overridden. Using IDEA's find-and-replace we
changed the keydown handler so pressing an arrow key hands control to the
keyboard (`pointer.active = false`), saved, and verified with an automated
browser test: pointer active after mouse move, inactive after ArrowRight, beam
target sweeping +0.82 rad while the key was held, pointer control restored on
the next mouse move, zero console errors. Screenshots of the project open in
IDEA, the find-and-replace debugging step, and the game running after the fix
are in `game/jetbrains-evidence/`, and the IDE-generated `.idea/` folder is
kept with the project as supporting evidence.
