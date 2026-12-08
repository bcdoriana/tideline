# Build a game about letting go

Build a complete game as a **single self-contained HTML file**. No build step, no npm, no CDN links, no external assets — it must run by double-clicking the file. Canvas 2D. It must work identically with a mouse and with a touchscreen.

---

## What the game is

The player writes a message in wet sand with their finger or cursor. The sea takes it.

The sea's pace is a mirror of the player's own. The faster and more urgently they draw, the sooner the next wave arrives and the further up the beach it reaches. The slower they draw — or the longer they simply stop and watch — the further out the water goes, and the longer it leaves their writing alone.

There is no way to win and no way to lose. There is no ending. The player stops when they are ready.

**The feeling to build for is calm acceptance, and relief.** Not melancholy, not suspense, not an eerie or liminal mood. The player should end up slower than they started, and feel better for it.

---

## The one rule that makes it work

Escalation alone is a punishment loop, and punishment produces frustration, not acceptance. So the sea must also **forgive, visibly, within a single wave cycle.**

Hold one internal value, `urgency`, from 0 to 1:

- It **rises** with the player's drawing speed — not how often they draw, but how fast the pointer moves.
- It **decays** toward 0 whenever they are slow or still.
- Make it asymmetric: tension builds faster than it releases, but it does release, and the player can see it releasing. If the sea only ever accelerates, the feeling is "I ruined it," never "I let go."

`urgency` drives everything at once, so the whole world answers the player's hand:

| urgency 0 (calm) | urgency 1 (urgent) |
|---|---|
| ~17s between waves | ~3.5s between waves |
| the water arrives slowly, and late | it arrives hard, and often |
| surf quiet and distant | surf loud and close |
| light warm, wide, golden | light cool, flat, grey |

**Every wave covers all the sand**, right to the bottom of the screen, and what it
covers it erases completely. Nothing written is permanent and nothing survives by
being out of reach — what the player's hand changes is how *soon* the water comes
and how hard it arrives, never whether it reaches them. That is the honest version
of the idea: you do not get to keep it by being quick, and you were never going to.

Starting numbers to tune from: speed above ~600 px/s begins adding urgency; sustained ~2000 px/s saturates it. Rise rate ~0.8/sec at maximum, decay ~0.18/sec when still.

**The player must be able to notice this.** Never tell them. Let the sea tell them — the surf rises in their ears, the foam line creeps up the beach, the light goes cool. Then let it all come back down when they slow. Within one cycle, not three.

---

## The moment the whole game is for

Because the game is open-ended, the payoff has to be a *state* the player can rest in, not an event that fires.

**Low tide.** After a sustained calm stretch, the water pulls genuinely far out. The sound thins. The sky opens up. A message can sit there, whole, for a long time — long enough that the player stops defending it and just looks at it.

**And then: a mark the player has stopped defending should be taken gently.** When they finish writing, lift their hand and simply watch, the wave that comes should not wipe. Give it a shape of its own: it creeps up the beach, slows as it arrives, and then *dwells* right at the top of the writing — where the sheet of water is thin enough to see straight through — while the letters soften and fill. Only once they are going does it carry on over the rest of the beach. Leave a faint ghost in the sand for a wave or two afterwards, then let that go too.

That is the entire emotional argument of the game, made without a single word: *the thing you stop gripping is the thing you get to watch leave beautifully.* Spend your effort here.

---

## First run

No tutorial, no menu, no instructions, no title card.

When the page loads, there is already a faint, mostly-washed-out message in the sand — somebody was here before. It teaches the premise in one image, with no text, and it goes out with the first wave.

---

## Drawing

- **Pointer Events only** (`pointerdown` / `pointermove` / `pointerup`), so mouse, touch and stylus are a single code path. Set `touch-action: none` on the canvas and use pointer capture. The page must not scroll, zoom, rubber-band or select text while drawing.
- A mark is a **groove in wet sand**, not a paint stroke: a darker, wetter interior with a slightly raised, lighter lip of displaced sand along both sides. Width should vary a little with speed — a fast stroke scratches thin, a slow one ploughs wide.
- Marks accumulate on a persistent sand layer. Interpolate between pointer samples so fast strokes don't break into dashes, and smooth the path so handwriting looks like handwriting.

## The water

- The waterline is an irregular curve that varies slowly along its length — layered noise, not a straight edge and never a rectangle wipe.
- Each wave runs up the beach fast and drains back slowly, and leaves a thin lace of foam at its furthest point that sinks away.
- Erasure is **partial and gradual**: sand washed over returns toward its base tone over the course of the wash, leaving ghosts that fade across the next cycle or two. Never snap a mark off.
- Sand the water has just left is darker and wetter, and dries back slowly.

## Look

Wet sand at dusk. The sand takes most of the screen; the horizon sits high or off the top entirely. Very low contrast — no pure black and no pure white anywhere. Sand in warm greys and taupes, water a desaturated blue-grey, foam slightly warmer than the water. Add a fine film grain over everything. Everything is soft; nothing has a hard edge.

## Sound

Sound carries most of the calm, so do not skip it. Synthesise it with the Web Audio API — no audio files.

- A surf loop (filtered noise, shaped by a slow envelope per wave) and one very low drone underneath.
- Map filter cutoff, volume and stereo width to `urgency`, so the sea gets louder and closer in the player's ears before they consciously notice the waves speeding up.
- No music. No UI sounds. **No sound on erasure** — erasure is not a failure.
- Browsers block audio until a gesture: start the audio context on the first pointer down. One faint mute control in a corner, and nothing else.

---

## Do not build

Claude's reflex is to build *a game*. This is not that. Explicitly:

- No score, no timer, no counter, no streak, no combo, no high score.
- No fail state, no "survive", no lives, no restart button, no game over.
- No menus, no HUD, no settings panel, no instructional text of any kind.
- No particle bursts, flashes, pops or anything that reads as a reward.
- No achievements and no progression.
- **Never frame the wave as an obstacle or enemy, in the code, the comments or the UI.** It is weather. Name things accordingly.

---

## How to write the file

- Put every feel-related number in a single `TUNING` constants block at the top of the file, with a short comment on each, so the numbers can be adjusted without hunting through the code.
- Delta-time on everything, so the feel is identical at 60Hz and 120Hz.
- Handle `devicePixelRatio` so lines are crisp on a retina screen, and handle window resize without losing the sand.
- Full viewport, no scrollbars.
- Keep the code readable and commented — it is going to be tuned by hand, repeatedly.

Build it in this order, and get each one feeling right before moving on: **sand and drawing → waves and erasure → the urgency coupling → sound → light.**

When the first pass is done, stop and show it, and tell me which numbers you'd reach for first to change the feel.
