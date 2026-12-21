# Drone Link - the complete adventure: all six worlds (iteration 9)

A bright 3D adventure for 8-10 year olds, built on three.js. Static files only, no build step.

## Put it on GitHub Pages
1. Create a repository (for example `drone-link`), or open your existing one.
2. Upload everything in this folder to the root, including the hidden `.nojekyll` file and `three.iife.js` (the local copy of three.js).
3. Settings > Pages > Source "Deploy from a branch", branch `main`, folder `/ (root)`. Save.
4. After a minute it is live at `https://<your-username>.github.io/drone-link/`.
5. If you replaced an older version, add `?v=9` to the link once so the phone fetches the new files.

## Play full screen
- Phone or tablet: open the link in Chrome and tap **Play full screen**, or Chrome menu > **Add to Home screen** to install it as an app (opens full screen, landscape).
- Light or dark panels: choose in the pause menu. It remembers your choice.

## Controls
- Touch: press anywhere on the left to move (the stick appears under your thumb). A talk/use, B jump, X gear, Y scan. Drag the right side to turn the camera, pinch to zoom. Tap your drone (or the 💗 button) to pat it.
- Keyboard: WASD to move, J (A), Space (B), I (X), U (Y), M map, N mini-map, Esc menu.
- In Aquaria: swim out into deep water and press B (it says Dive) to go under inside your drone's air bubble; press B again (Surface) to swim up. Air vents (bubble columns) refill your air. The tide sign shows when sandbars are out.
- In Skyreach: jump, then press B again in the air to glide. Step onto a swirling updraft pad to be thrown high into the air. If you fall, your drone floats you back up.
- In Frostveil: on frozen lakes you slide, so steer early. Stand by a campfire to heal your drones.
- In Ember Hollow: lava never hurts you, it just bounces you back. Walk on the dark stepping stones. Heat vents throw you high, and hot springs heal your drones.
- In Umbra: every area starts grey. Beat the shades at its Grey Beacon and touch it to bring the colour back. Every coloured area makes the Hollow Core weaker.
- Travel: Dad's Drone Lab has a Portal Room. Each world's arch lights up once you have reached that world, and every world's landing portal takes you home to the Lab.
- Rumbles: when 4 or more enemies join a fight, every drone in your party takes its own turn, and you choose each one's move.

Three save slots, kept on the device, with an automatic backup of each slot.

## Test mode (for testing only)
Add `?test=1` to the link (for example `https://<your-username>.github.io/drone-link/?test=1`), or tap **Paused** five times in the pause menu. Test mode has its own save and never touches the three real slots. Beside the pond in Bloomhaven, the Test Portals ring jumps to the start of any built world (all six worlds, 100 species); a gold portal at each world's landing brings you back.
