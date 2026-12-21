# Eastlight

[**Open Eastlight on GitHub Pages**](https://andrewliew86.github.io/Basic-astrophotography-app/)

Eastlight helps you pick a deep-sky target, check when it clears your horizon and explore nearby objects through your own photographs. The browser app includes 75 targets and a sky graph. You can use it without an account, Obsidian, Neo4j or a local vault.

## Plan a night

1. Open **Set observing location** and enter decimal degrees. South and west are negative. Select **Apply location**. If you skip this step, the planner uses demo coordinates of 0°, 0°.
2. Check **Horizon**. The default is an estimated treeline from north through east to south. Adjust each 15° bearing for your site. The planner excludes the western half of the sky and adds 2° above the interpolated horizon.
3. In **Night planner**, choose an evening and session length. Search for a name or catalogue ID such as `Sh2-302`. Times follow your device’s time zone. For a remote site, check the time difference.
4. Review the altitude curve, Moon separation and suggested LP filter. The planner checks the centre of the field. Trees can still clip the corners. Confirm the filter on your telescope.

## Explore the knowledge graph

Try **Sky graph → Explore graph** and select **Snowman Nebula**. Click **M47** to expand its links while keeping Snowman in view. Click the gold **Puppis** node to reveal other targets in that constellation.

| Action | Result |
| --- | --- |
| Click a target | Select it and expand its incoming and outgoing links. Solid lines connect targets. |
| Click a gold node | Expand a constellation. Dashed lines show membership. |
| Drag a node or the background | Move one target or pan the graph. |
| Scroll or use + and − | Zoom. **Fit graph** brings everything back into view. |
| **Undo** or **Restart here** | Reverse an expansion or rebuild around the selected target. |
| **Use planner target** or **View in planner** | Carry your selection between the planner and graph. |

## Add your photographs

1. Select the target in **Sky graph**. Check the name above **Add photos** before attaching an image.
2. Choose **Add photos** for JPEG, PNG or WebP files. For a FITS stack, open it in **Image lab**, adjust the stretch, then return to the target and choose **Use Image lab preview**.
3. The latest photo becomes the node thumbnail. Click a gallery image to enlarge it, or switch to **My photographs** to browse photographed targets.

Photos attach to existing targets. They do not create separate catalogue entries. Eastlight saves resized JPEG copies in this browser, so keep your original files.

## Add a connection without Obsidian

You can edit a plain Markdown file in any text editor. For example, to connect Snowman to Rosette while keeping Snowman’s three original outgoing links, save the following as **`Sh2-302 - Snowman Nebula.md`** in UTF-8.

```md
# Snowman Nebula

## Nearby
[[M47 - Puppis twins]]
[[M46 - Puppis cluster]]
[[NGC 2359 - Thor’s Helmet]]

## Another field to try
[[NGC 2237 - Rosette]]
```

In **Sky graph → Obsidian links & photo backup → Read target notes**, select the file. Choose **Explore graph** and select Snowman. Rosette should appear alongside the original neighbours.

- The filename must match the catalogue exactly, including punctuation and the `.md` extension. Use the destination filename without `.md` inside double brackets.
- Reading a note **replaces its outgoing links for this page session**. Keep any links you want to preserve. Incoming links from other notes can still appear.
- If you already use the Eastlight vault, select one or more Markdown files from its **Targets** folder. Changes do not sync automatically. Reloading the page restores the built-in links.
- **New targets** require a catalogue update in [index.html](index.html). A new Markdown filename alone is ignored. For a permanent addition, include the target ID, name, J2000 coordinates, object type, angular size, constellation and graph links in a repository change.

<details>
<summary>Exact filenames for all 75 target notes</summary>

- `Canopus - Alpha Carinae.md`
- `Gum 12 - Gum Nebula.md`
- `IC 2118 - Witch Head.md`
- `IC 2177 - Seagull Nebula.md`
- `IC 2944 - Running Chicken.md`
- `IC 434 - Horsehead.md`
- `LMC - Large Magellanic Cloud.md`
- `M1 - Crab Nebula.md`
- `M104 - Sombrero.md`
- `M16 - Eagle.md`
- `M17 - Swan.md`
- `M2 - Aquarius globular.md`
- `M20 - Trifid.md`
- `M41 - Little Beehive.md`
- `M42 - Orion Nebula.md`
- `M45 - Pleiades.md`
- `M46 - Puppis cluster.md`
- `M47 - Puppis twins.md`
- `M74 - Phantom Galaxy.md`
- `M77 - Cetus A.md`
- `M78 - The twin glow.md`
- `M8 - Lagoon.md`
- `M83 - Southern Pinwheel.md`
- `MW9 - South Celestial Serpent.md`
- `NGC 104 - 47 Tucanae.md`
- `NGC 1055 - Cetus edge-on.md`
- `NGC 1072 - Cetus companion field.md`
- `NGC 1232 - Eye of God.md`
- `NGC 1313 - Topsy Turvy.md`
- `NGC 1365 - Great Barred Spiral.md`
- `NGC 1399 - Fornax core.md`
- `NGC 1433 - Clockwork spiral.md`
- `NGC 1499 - California.md`
- `NGC 1566 - Spanish Dancer.md`
- `NGC 1672 - Dorado spiral.md`
- `NGC 1763 - Bean Nebula.md`
- `NGC 1788 - Cosmic Bat.md`
- `NGC 1999 - Keyhole in Orion.md`
- `NGC 2014 - Cosmic Reef.md`
- `NGC 2024 - Flame Nebula.md`
- `NGC 2070 - Tarantula.md`
- `NGC 2174 - Monkey Head.md`
- `NGC 2237 - Rosette.md`
- `NGC 2264 - Christmas Tree.md`
- `NGC 2359 - Thor’s Helmet.md`
- `NGC 2467 - Skull and Crossbones.md`
- `NGC 247 - Needle’s Eye.md`
- `NGC 2516 - Southern Beehive.md`
- `NGC 253 - Sculptor Galaxy.md`
- `NGC 2736 - Pencil Nebula.md`
- `NGC 300 - Sculptor spiral.md`
- `NGC 3324 - Gabriela Mistral.md`
- `NGC 3372 - Carina Nebula.md`
- `NGC 3532 - Wishing Well.md`
- `NGC 3572 - NGC 3572 cluster.md`
- `NGC 3576 - Statue of Liberty.md`
- `NGC 3628 - Hamburger Galaxy.md`
- `NGC 4755 - Jewel Box.md`
- `NGC 5128 - Centaurus A.md`
- `NGC 5139 - Omega Centauri.md`
- `NGC 55 - String of Pearls.md`
- `NGC 6188 - Fighting Dragons.md`
- `NGC 6334 - Cat’s Paw.md`
- `NGC 6872 - Condor Galaxy.md`
- `NGC 7293 - Helix.md`
- `SMC - Small Magellanic Cloud.md`
- `SX Phe - SX Phoenicis.md`
- `Sh2-240 - Spaghetti Nebula.md`
- `Sh2-245 - Eridanus Loop.md`
- `Sh2-264 - Angelfish.md`
- `Sh2-276 - Barnard’s Loop.md`
- `Sh2-302 - Snowman Nebula.md`
- `Sh2-308 - Dolphin Head.md`
- `Sirius - Alpha Canis Majoris.md`
- `Vela SNR - Vela remnant.md`

</details>

## Privacy and backups

Coordinates are temporary unless you select **Remember in this browser**. Use **Forget location** to clear a saved site. Requesting a weather forecast sends coordinates rounded to 0.1° to Open-Meteo.

Photos, notes and observation logs are processed in the browser. The app does not upload them to this repository. Before clearing site data or moving to another browser, make both backups.

- **Logbook → Export JSON** saves sessions and planner settings. **Import JSON** replaces the current logbook and settings.
- **Sky graph → Obsidian links & photo backup → Export photos** saves the resized photo collection. Use **Restore photos** to import it.

Keep custom Markdown notes separately. Neither backup includes those files.

## Run locally

From a checkout of this repository, run `python -m http.server 8000 --bind 127.0.0.1` and open [localhost:8000](http://127.0.0.1:8000/). No build step is required. Localhost and GitHub Pages have separate browser storage.
