# Black Hole

A black hole you can fly around in your browser. The bending of light is calculated for every pixel, live, on your graphics card.

![A black hole with a glowing disk of gas, its far side bent up over the shadow](preview.jpg)

## Controls

| Action | How |
|---|---|
| Orbit | Drag, or arrow keys |
| Move closer or farther | Scroll, pinch, or `+` and `-` |
| Hide the controls | `H` |

Turn off **Bend light** to see the same disk without gravity affecting light. Turn off **Doppler** to see both sides glow evenly.

## How it works

For each pixel, the program follows a ray of light backward from the camera. At every step, gravity bends the ray using the equation for light around a non-spinning (Schwarzschild) black hole. A ray can end three ways:

1. It crosses the horizon, so the pixel is black.
2. It passes through the disk, so it picks up the disk's glow.
3. It escapes, so it shows the stars in that direction.

The disk gets hotter toward the middle. Its inner gas moves at half the speed of light, which is why the side coming toward you is brighter.

**Check:** the shadow's size matches the exact formula to within about 0.2% at 6, 19 and 40 horizon radii.

## What isn't realistic

- The black hole doesn't spin. Real ones usually do.
- Real disks are far hotter and glow mostly in X-rays. The colours here are shifted so you can see them.
- The gas pattern and stars are made up.

## Files

- `index.html`: the whole program, with no libraries
- `preview.jpg`: the picture above
