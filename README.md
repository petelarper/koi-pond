# Koi pond

A real-time 3D koi pond in a small Japanese garden, built with WebGL2 and custom GLSL shaders.

![The rake, the gravel garden, the moon gate and the pond](docs/screenshot.jpg)

## What's in it

- Rebuilt light, water, trees, moss, stones and pavilion for a big step up in realism ([before and after](docs/before-after.jpg))
- A Photo real look in Settings > Style, with real photographed leaves, grass, bark, stone and water ([wide view](docs/photo-wide.jpg), [water](docs/photo-water.jpg), [grass](docs/photo-grass.jpg), [leaves](docs/photo-leaves.jpg)). Fairy tale stays the default, and the pictures load only when you switch to Photo real
- Fairy tale light: pearl and rose rain with the lanterns lit, deep blue nights, and cherry blossom that stays pink by lantern light ([rain and night, before and after](docs/rain-and-night.jpg))
- You start behind a moon gate and walk into the garden
- A hand-held rake that leaves lasting lines in the gravel, and flips over to smooth them
- The bell, water, tea, bamboo and lanterns are worked by hand
- Rippling water with refraction, caustics and reflections
- Koi that swim up to be fed by hand and come to know you, and a shining golden koi
- Things to do as you wander: tip the bamboo fountain, light the stone lantern, shake the cherry tree, float paper lanterns and a folded paper boat, skip stones, ring the temple bell, rake the gravel, startle a frog, watch a dragonfly land, or sit and watch a day go by
- Stepping stones across the pond, and a tea pavilion with a glass wind chime
- A grey heron that drops in to fish, sparrows, birdsong, crickets and a trickling cascade
- A journal of eighteen moments to discover, each kept with a small photo of the view, with hints and a quiet festival when it's full
- Recovers by itself if Safari on iPhone resets the graphics
- A photo mode
- Maple and cherry trees, lily pads, a stone lantern, swaying grass and raked gravel
- Soft shadows, bloom, sun shafts and filmic tone mapping
- A day-to-night cycle and quality settings up to Ultra

## Controls

- **Move:** WASD on desktop, the touch joystick on a phone
- **Look:** on desktop, click once and the view follows the mouse, with no dragging
- **Interact:** walk up to things in the garden and use them; a soft ring marks what's in reach

## Run it

There's no build step. `index.html` runs on its own, and the Photo real look loads its pictures from the `photo/` folder beside it (`photo/s/` holds smaller copies for phones). Serve the folder so the pictures can load:

```
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Credits

The photo textures, models and code it builds on are listed with their licences in [CREDITS.md](CREDITS.md).
