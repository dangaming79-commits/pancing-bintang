# Pancing Bintang (Star Fishing)

![Pancing Bintang](images/cover.jpg)

**A cozy 3D arcade game for the browser.** A golden fishing hook swings from a rod under the night sky while smiling stars drift past. Drop the hook at the right moment to catch them. Hit a star dead center for a PERFECT +3. Watch out for the grumpy storm clouds.

**▶ Play:** https://dangaming79-commits.github.io/pancing-bintang/

Entry for the **Meshy Z-Axis Awards 2026**, Gaming track.

---

## How to play

| Action | Keyboard | Mouse / Touch |
|---|---|---|
| Drop the hook | Space or ↓ | Click / tap the screen or the DROP HOOK button |
| Pause | P or Esc | ⏸ button |
| Sound on/off | M | 🔊 button |

- The hook swings left and right. Drop it when a star is right below.
- Hook a star = **+1 point**. Dead center = **PERFECT, +3 points**.
- The higher your score, the faster the stars fly and the hook swings.
- A star that escapes costs **1 life** (you have 3).
- Hooking a **storm cloud** is an instant game over.

Works in any modern browser on desktop, tablet and phone. Available in **Bahasa Indonesia** and **English** (INDO / ENG switch on the dashboard). Your best score and language are remembered.

## Screenshots

| | |
|---|---|
| ![](images/screenshot-1.jpg) | ![](images/screenshot-2.jpg) |
| ![](images/screenshot-3.jpg) | ![](images/screenshot-4.jpg) |

## How it was made

**3D models: Meshy.** The smiling star and the golden hook with its red bead were made from concept images with Meshy Image to 3D and exported as GLB.

| Concept | Concept |
|---|---|
| ![](images/bintang-konsep-meshy.png) | ![](images/kail-konsep-meshy.png) |

One star model is cloned for every star in the sky, each with a slightly different size.

**Code: Claude + Three.js.** The game is a single HTML file. Both Meshy models are embedded inside it, so it needs no assets folder. The hook swing is a pendulum, catches are checked by distance from the hook tip (inside 0.30 × star size = PERFECT), and every sound is generated live with Web Audio. There are no audio files.

**Problems solved along the way**

- **Pale white models.** The textures inside the GLB loaded through `blob:` URLs, which failed inside a sandboxed iframe, so the star and hook showed up white. The fix reads the texture bytes straight from the GLB file and decodes them with `createImageBitmap`.
- **Model failed to load.** `GLTFLoader.load()` built a request from a relative path and crashed with "Failed to parse URL". The game now fetches the GLB bytes itself, checks the `glTF` header, and passes them to `GLTFLoader.parse()`. If anything fails, simple backup models are used instead, and the dashboard shows which models are active.

## Files

```
index.html     The whole game. Both Meshy models are embedded inside it.
models/        The original Meshy models as separate GLB files, for reference.
images/        Cover, screenshots and concept images.
```

To run it locally, open `index.html` in a browser. Everything runs offline. Only the fonts load from the internet.

## Credits

- 3D models: [Meshy](https://www.meshy.ai) (Image to 3D)
- 3D engine: [Three.js](https://threejs.org)
- Code: Claude (Anthropic)
- Fonts: Baloo 2 and Nunito (Google Fonts)
