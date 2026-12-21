# Koi pond

A real-time 3D koi pond in a small Japanese garden, built with WebGL2 and custom GLSL shaders.

![Koi pond at golden hour](docs/screenshot.png)

## What's in it

- Rippling water with refraction, caustics and reflections
- Koi that swim up to be fed by hand
- Things to do as you wander: tip the bamboo fountain, light the stone lantern, shake the cherry tree, float paper lanterns, skip stones, ring the temple bell, rake the gravel, or sit and watch a day go by
- A short journal of eleven moments to discover
- A photo mode
- Maple and cherry trees, lily pads, a stone lantern, swaying grass and raked gravel
- Soft shadows, bloom, sun shafts and filmic tone mapping
- A day-to-night cycle and quality settings up to Ultra

## Controls

- **Move:** WASD on desktop, the touch joystick on a phone
- **Interact:** walk up to things in the garden and use them; a soft ring marks what's in reach

## Run it

It's a single self-contained `index.html` with no build step. Open it in a browser with WebGL2, or serve the folder:

```
python3 -m http.server 8000
```

Then visit http://localhost:8000.
