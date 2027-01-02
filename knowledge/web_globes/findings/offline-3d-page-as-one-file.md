---
id: offline-3d-page-as-one-file
typ: befund
status: getragen
thema: knowledge/web_globes
stand: 2027-01-02
herkunft: Claude Code session on Alita, 2027-01-02 (viewer of an invented space station, three.js r180)
verweist_auf: [cesium-render-loop-crash, cesium-api-drift]
---

# A large 3D scene as one HTML file that opens with a double click: what it needs, and where the time goes

## Statement
A scene with 90,229 parts fits into one HTML file of 1.26 MB (three.js, two fonts, all code, no pictures, no server,
no internet) and runs at 30 pictures per second on the graphics unit of an office processor. Four groups of traps cost
the time, not the modelling.

**1. One file.** A page opened from the disk may not load its own modules: Chromium and Firefox 162 both refused (tested).
Way without a bundler: an import map whose entries are `data:` URLs, one per module. Relative imports inside a module
have no base there, so every `./shape.js` is renamed to a plain name such as `hm/shape`; three.js itself imports
`./three.core.min.js` and needs the same. Put long licence texts *behind* `<meta charset>`: browsers look for it only in
the first 1024 bytes, otherwise "°" may turn into garbage. The fonts' licence (OFL) must travel with the file.

**2. Speed on an integrated chip** (Intel UHD 770, 1920 x 1080, own measurement with `readPixels` after each picture).
The first version needed 42 ms per picture from far away, the last one 18 ms with more parts in it:
- Sky, planet and glow were 24 to 29 ms, because their noise was calculated for every pixel. Painted once into a cube
  map (sky, planet) and read from a 64 x 64 x 64 noise texture (surfaces) they nearly vanish.
- Every draw call cost about 15 microseconds. 1,067 calls became 127 to 375 by drawing everything far away as one
  instanced call per body, sorted by size, so that parts smaller than a pixel are cut off at the end of the list.
- Near bodies first: what they hide is not shaded.
- Edge smoothing as one pass over the finished picture instead of multisampling.
- Fine detail (joints, rivets, windows, rooms behind them) belongs into the surface shader, not into triangles. It stays
  sharp at any distance, and the shader skips it when one pixel covers more than the detail.

**3. Camera.** Circling around a point works outside and fails inside: in a 6 km wide gap one drag threw the camera
through the wall. Inside (walls near on all sides) dragging must turn the head instead, and walls must be solid for
every movement except zooming out. When a wall stops the camera, the part of its target that lies behind the wall has to
be deleted, otherwise the camera seems to stick there.

**4. Foreign frames.** In a sandboxed frame the browser may refuse to catch the mouse (pointer lock). Listen for
`pointerlockerror` and say "drag to look around" instead of "move the mouse".

## Holds for
Viewers, models and small games that somebody opens offline or on a group drive, up to a few MB.

## Does not hold for
Photo textures and scanned models (then the file grows by their size times 1.33), and pages on a server: there normal
modules are simpler.

## Breaks if
A browser stops accepting `data:` URLs in import maps, or a chip has cheap draw calls and slow memory (then the one
large call does not help).

## Reading
- Own runs, 2027-01-02: Chromium under Linux on the UHD 770 (file opened from disk: all nine places, mouse, keys, touch
  on a phone-sized screen; no request to the outside), Firefox 162 without a graphics card (right picture, 5 to 9 per
  second). Not tested: Windows, macOS, Safari, a real phone.
- Trap in the test itself: geckodriver switches Firefox' file rule off (`security.fileuri.strict_origin_policy`), so loose
  modules seem to work from the disk. Set it to true in the test, then the result is the one a visitor gets.
- Test without the NVIDIA card (it may be locked by a job): Chromium with `--use-gl=angle --use-angle=vulkan
  --enable-features=Vulkan --ignore-gpu-blocklist` and `VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/intel_icd.json`.
  Look at pictures *and* drive the page with real mouse and key events: three of the faults above (camera through the
  wall, stale caption, frozen page after a driver reset) showed up only in the driven test.
- three.js release 180, MIT, https://github.com/mrdoob/three.js
- Character set within the first 1024 bytes: HTML Living Standard,
  https://html.spec.whatwg.org/multipage/semantics.html#charset (read 2027-01-02).
- Import map values must be a valid absolute URL (a `data:` URL is one) or start with `/`, `./` or `../`: MDN,
  https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/script/type/importmap (read 2027-01-02).

## Linked
- [cesium-render-loop-crash](../risks/cesium-render-loop-crash.md)
- [cesium-api-drift](../rules/cesium-api-drift.md)
