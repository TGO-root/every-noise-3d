# Every Noise 3D (experimental)

**Live demo:** https://tgo-root.github.io/every-noise-3d/


An experimental 3D version of a map of music genres, built to help you **discover new genres**.
Each genre is placed in space so that genres that sound alike sit close together. Click a genre
to hear its demo and see an example artist, or fly through the map in a spaceship and find
neighbours you did not know.

> This is an experimental prototype, not an official product.

## Purpose

- **Discover** styles you do not know, by following neighbours on the map.
- **Listen** to a demo of each genre without searching by hand.
- **Explore** how genres relate to each other (for example, the right side of the map is spikier,
  and the top is more mechanical).

## Based on

- **Every Noise at Once** by Glenn McDonald, the original genre map (everynoise.com).
- **Every-Noise-at-Once (GitHub Pages)** by quint-t, a static port of the original page that this
  project started from (github.com/quint-t/Every-Noise-at-Once).
- **Three.js**, used for the 3D scene (loaded from a CDN).

Respect to **nimaDW**, whose work inspired the idea behind this project.

Built by **TGO.lab**. The original site is everynoise.com.

## Files

```
index.html           3D map: names as text, right panel, dynamic island player, road mode, explore, guide
artists.html         list of artists with search, genre filter and playback
data/genres3d.js     genre positions and examples for the 3D map
data/genres.js       genre data (one example track per genre) for artists.html
data/genres.json     the same data as JSON
LICENSE              MIT license for the code (see the note on data below)
```

## Running it

Open `index.html` directly in a browser. The data is loaded through script files, so no server
is needed. A local server also works:

```
python3 -m http.server
```

Three.js loads from a CDN, so an internet connection is needed.

## Controls

**Map**
- Wheel or `↑` `↓`: scroll through the genres
- `Shift` + wheel: zoom
- Drag: rotate the view
- Search box + `Enter`: jump to a genre
- Click a genre name: play its demo and open its panel

**Explore** (press **✦ explore** on the left)
- A random genre starts playing and the camera circles around it
- `→` or `Space`: next random genre (it also moves on when a demo ends)
- `Esc` or ✕: close explore

**Road mode** (press **road**)
- `W` `S` thrust, `A` `D` strafe, `R` `F` up and down, `←` `→` `↑` `↓` turn, `Q` `E` roll
- `Space`: switch between auto cruise and manual
- Aim the crosshair at a genre and click it, or fly into a name
- `Esc` or **exit**: leave road mode

## Limits

- Previews come from Spotify. Some may have been removed; the page shows a message when that happens.
- The panel shows one example track per genre. The full artist lists are on everynoise.com, linked
  from the bottom of the panel.
- Please respect the rights of the original authors and of Spotify when you reuse or publish this
  content.

## License

The code in this repository is released under the MIT License (see `LICENSE`).

The genre names, example tracks and preview links come from Every Noise at Once (Glenn McDonald)
and from Spotify. They are not covered by the MIT license. Check their terms before reusing that content.
