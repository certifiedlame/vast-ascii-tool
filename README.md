# ASCII 3D Viewer

Renders 3D models as animated ASCII art in the browser (three.js, all on the GPU).

Live: https://certifiedlame.github.io/vast-ascii-tool/

- Built-in shapes, or drop `.glb` / `.gltf` / `.obj` (+ `.mtl` + textures) / `.fbx` / `.stl` / `.ply`
- Colour from the model's materials and textures, a custom texture image, or one colour per part
- Edge characters on silhouettes and creases, editable character ramps and fonts
- Animated backgrounds (digital rain, stars, noise, plasma, ripples, grid, scan bars, warp)
- Gaussian splat blend: the model is also turned into soft gaussian splats (coloured by materials, textures or parts) and merged with the ASCII — splats under text, tinted characters, dissolve, scanning wipe, additive, splats only
- Depth: distance fade, characters shrinking with distance, lit/embossed characters that follow the surface lighting, and an extruded 3D shadow behind each character
- Post effects: glow, trails, scanlines, CRT curve, colour fringing, vignette, grain, flicker
- Looks presets, randomizer, saved presets (browser storage / .json)
- Export PNG, WebM video, or the frame as plain text

Local: `node serve.js 5195` then open http://localhost:5195/
