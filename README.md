# tideline

**[Play it →](https://bcdoriana.github.io/tideline/)**

A browser game about letting go of things you can't control.

You write a message in wet sand. The sea takes it.

The sea's pace mirrors your own. The faster and more urgently you draw, the sooner
the next wave arrives and the harder it comes. Slow down — or stop and simply watch —
and the water goes out, and you get longer before it returns.

Every wave reaches you in the end. You cannot keep what you wrote by being quick, and
you were never going to. There is no score, no timer and no way to lose. You stop when
you are ready.

## Running it

[Play it in a browser](https://bcdoriana.github.io/tideline/), or clone the repo and
open `index.html` directly — one file, no build step, no dependencies. Works with a
mouse or a touchscreen.

## How it works

One value, `urgency`, rises with how fast you draw and falls when you are still, and
it drives the waves, the light and the sound together. Every wave covers the whole
beach — what your hand changes is how soon it comes and how hard it arrives, never
whether it reaches you. Leave a message alone long enough and the wave that comes for
it creeps up, dwells over the writing while the letters soften, and only then goes on.

Every number that decides how it feels is in the `TUNING` block at the top of
[`index.html`](index.html).

[`sand-game-prompt.md`](sand-game-prompt.md) is the design brief it was built from.
