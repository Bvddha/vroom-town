# Vroom Town

A little learning game for toddlers — counting, colors, ABCs, a car paint shop and free-play beeping cars.
It runs in any web browser (including the LeapPad's), and talks with a recorded friendly voice
(clips in `clips/`), falling back to the device's own voice if the clips can't load.

**Play it:** https://bvddha.github.io/vroom-town/

It behaves like an app when opened from a link: the game fills the visible screen and refits when
browser bars come and go or the device rotates; swipes and drags stay in the game instead of
scrolling or refreshing the page; and a **Play fullscreen** button appears on the home screen in
browsers that support fullscreen (the game keeps going if fullscreen is unavailable or exited).

The game is `index.html`; voice clips live in `clips/`.
