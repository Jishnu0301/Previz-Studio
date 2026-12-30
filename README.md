# Previz Studio

A 3D previsualization studio that runs in your browser. Block a scene, find your camera angles, and export stills, clips, depth passes and storyboards to use as references for AI video or a real shoot.

![Previz Studio showing the night living room demo](docs/screenshot.png)

No install, no build step and no account. The whole studio is one HTML page plus a folder for the optional depth engine.

## What it does

- **Build sets:** rooms with real measurements, props, basic shapes, or your own `.glb` models
- **Direct a cast:** add characters, pose them, or drive them around like a game
- **Light it:** place lights with colour temperature and intensity
- **Work the camera:** real lens lengths, keyframes, saved angles, suggested shot lists
- **Cut a sequence:** several shots in one project, each with its own camera
- **Export:** stills, MP4 clips, annotated clips with lens data, depth passes, shot notes, angle sheets, PDF storyboards
- **Photos to a 3D room (beta):** turns photos of a real room into a rough 3D set, processed on your device

## Run it

The page loads files from the `depth` folder, so open it through a small local server:

```bash
cd previz-studio
python3 -m http.server 8000
```

Then open <http://localhost:8000> in a recent version of Chrome or Edge.

You need an internet connection, because Three.js and two other libraries load from the jsDelivr CDN.

**To host it free on GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `root`.

## What works where

| Feature | On your own computer or GitHub Pages | Inside claude.ai |
|---|---|---|
| Stage, cast, lights, camera, sequences | Yes | Yes |
| Exports | Yes, as normal browser downloads | Yes |
| Photos to a 3D room (beta) | Yes, about 38 MB on first use | Yes |
| Saved projects | In this browser only | Synced to your account |
| Scene Builder (describe a scene in words) | No | Yes |

Projects saved in a browser disappear if you clear its data. Use **Projects → Export current (JSON)** to keep a backup.

## Files

| Path | What it is |
|---|---|
| `index.html` | The studio: interface, 3D engine code and built-in sets |
| `depth/model-0.bin` to `model-4.bin` | Depth model, split into five parts |
| `depth/ort.js`, `depth/ort-glue.js`, `depth/ort-0.bin`, `depth/ort-1.bin` | ONNX Runtime Web 1.22.0, which runs the model |

## Contributing

Issues and pull requests are welcome. Please say which browser you used, and attach an exported project JSON if the problem is with a particular scene.

## Licence

The studio is released under the [MIT licence](LICENSE). Bundled third-party files keep their own licences, listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Built with [Claude](https://claude.ai).
