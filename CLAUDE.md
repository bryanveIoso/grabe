# Notes for adding games

Every game page must not zoom, so a toddler can't pinch or double-tap it bigger.

When you add a game, copy the no-zoom part of the head from any existing game's index.html:

- the viewport tag: width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no, viewport-fit=cover
- the block that starts with the comment "no-zoom:" (a one-line style and a small script) right under it

The script blocks iOS Safari's pinch gestures, two-finger touchmove, double-tap, ctrl+wheel and ctrl +/- zoom. It only cancels the browser's zoom, so pointer events, drags and multi-touch play still work.
