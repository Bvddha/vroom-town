# Vroom Town

A little learning game for toddlers, with seven games:

- **Count**: tap each car to count it.
- **Colors**: find the car in the color you hear.
- **ABC**: find the letter on the road signs.
- **Flip it!**: each car hides a letter or number underneath; tap cars to flip them upside down until you find the one asked for.
- **Park it!**: each car has a shape on its roof; tap the garage with the same shape and the car drives inside.
- **Paint**: a car paint shop.
- **Beep!**: free-play beeping cars.

A friendly recorded voice explains every game. If your child gets stuck, the game repeats the
question, then a little hand points to what to tap. Voice clips are in `clips/`; their text is listed in
`clips/manifest.json`. If the clips can't load, the game uses the device's own voice.

**Play it:** https://bvddha.github.io/vroom-town/

It behaves like an app when opened from a link:

- The game fills the visible screen, and refits when browser bars come and go or the device rotates.
- Swipes and drags stay in the game instead of scrolling or refreshing the page.
- A **Play fullscreen** button appears on the home screen in browsers that support fullscreen. The game keeps going if fullscreen is unavailable or exited.

The game is `index.html`.
