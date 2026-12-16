# Relief Atlas

An interactive 3D world map in the browser, with exaggerated terrain, NASA night-time city lights and colors you can adjust.

**Live demo:** https://magex9.github.io/relief-atlas/

## Features

- **Three map shapes:** a 2:1 paper map, a true-area Equal Earth map and a globe. The map morphs smoothly from one to the next.
- **Elevation exaggeration:** from flat to 150× real height. You can also set how much the mountains stand out, the shadow depth and the direction of the light.
- **City lights:** from NASA Black Marble, with adjustable brightness, color and filtering, plus optional labels for about 40 major cities.
- **Five styles:** Amber hologram, ISS night, Day and night, Relief atlas and Ice blue, each with its own frame. Eight colors can be changed individually.
- **Day and night lighting:** real day and night for any date and time, or lights everywhere.
- **ISS flyby:** follows the station's 51.6° orbit at an adjustable speed, altitude and camera angle.
- **Polar ice:** Antarctica and the high-Arctic land can be hidden so they show as ocean.
- **Saved settings:** settings are saved in your browser.

## Running it

The page loads its images with `fetch`, so it needs to be served over HTTP. Opening `index.html` straight from disk won't work.

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

It also works on GitHub Pages. three.js r170 loads from jsDelivr.

## Controls

- **Flat maps:** drag to pan, scroll or pinch to zoom, and right-drag or use a two-finger twist to tilt.
- **Globe:** drag to spin and scroll to zoom.
- **Flyby:** press Esc or tap the map to leave the flyby.

## Credits

- Elevation, water mask, Blue Marble and night-lights images: NASA Visible Earth / Earth Observatory. They're redistributed in the [three-globe](https://github.com/vasturiano/three-globe) examples (MIT).
- Rendering: [three.js](https://threejs.org) (MIT).
