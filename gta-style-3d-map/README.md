# GTA-style 3D map of your own town (three.js + OpenStreetMap)

A prompt that makes an AI coding agent build a drivable 3D map of any real town. One HTML file, no server, no API key.

[한국어](README.ko.md) · [日本語](README.ja.md) · [All prompts](../README.md)

![Driving in Tokyo, Seoul and Hollywood on the finished map](preview.jpg)

## Prompt

Replace `[YOUR LANDMARK]`, then paste it into your agent in an empty folder.

```text
Build one index.html: a realistic GTA-style 3D map of any town, that I can drive around.
- three.js from a CDN. No build step, no API keys. Must work when I double-click it.
- Search box: Nominatim finds the place, Overpass gives buildings, roads, water and parks 800 m around. Hills: AWS Terrarium tiles.
- Model [YOUR LANDMARK] in detail at its real spot.
- Car: CarConcept.glb from KhronosGroup/glTF-Sample-Assets, no logos. Arrow keys or touch, chase camera, stops at walls.
- Poly Haven sunset sky, asphalt and wall photos. Soft shadows, haze, puddles.
- Buildings with deep windows, shops and roof details. Trees, traffic.
- Round radar, M for full map, big place name. Credit OpenStreetMap and every asset.
Look at screenshots and keep fixing the worst thing.
```

The prompt alone, pasted once into Claude Opus 5.6 with Tokyo Tower as the landmark, made this in 37 minutes:

![Driving at sunset past Tokyo Tower, and the full map](prompt-only.jpg)

To get closer to the first picture, also give it [details.txt](details.txt): asset links, licences, and how to do the light, roads and buildings.

## Run it

Open `index.html` in Chrome and type a town. Drive with the arrow keys. M opens the map. It needs internet for the map data and materials.

## Host it

Put `index.html` in a GitHub repository, then turn on **Settings → Pages**. Any static host works. Keep the credits on the page.

## Good to know

- The first picture took three rounds of prompts with Claude Opus 5.6, about 100 minutes. `details.txt` was written from that work.
- Streets, building outlines and hills are real data. Building fronts and many heights are guesses.
- The free map servers are shared: search one place at a time. For a busy site, use your own map data server.
- Not connected to Rockstar Games or Take-Two.

## Credits

Map: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) (ODbL). Terrain: Mapzen, AWS. Car: Eric Chadwick / Darmstadt Graphics Group (CC BY 4.0, changed). Sky and materials: [Poly Haven](https://polyhaven.com) (CC0).
