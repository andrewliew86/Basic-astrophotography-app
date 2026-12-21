# Eastlight

[**Open Eastlight on GitHub Pages**](https://andrewliew86.github.io/Basic-astrophotography-app/)

Eastlight helps you pick a deep-sky target, check when it clears your horizon and explore nearby objects through your own photographs. Eastlight starts with 75 targets. Its built-in graph editor works in your browser without an account or a separate installation.

## Plan a night

1. Open **Set observing location** and enter decimal degrees. South and west are negative. Select **Apply location**. If you skip this step, the planner uses demo coordinates of 0°, 0°.
2. Check **Horizon**. The default is an estimated treeline from north through east to south. Adjust each 15° bearing for your site. The planner excludes the western half of the sky and adds 2° above the interpolated horizon.
3. In **Night planner**, choose an evening and session length. Search for a name or catalogue ID such as `Sh2-302`. Times follow your device’s time zone. For a remote site, check the time difference.
4. Review the altitude curve, Moon separation and suggested LP filter. The planner checks the centre of the field. Trees can still clip the corners. Confirm the filter on your telescope.

## Explore the knowledge graph

Try **Sky graph → Explore graph** and select **Snowman Nebula**. Click **M47** to inspect its details, then double-click it to reveal more links. The app bundles [Cytoscape.js 3.33.1](https://github.com/cytoscape/cytoscape.js/tree/v3.33.1) locally. Keep `cytoscape.min.js` beside `index.html` when running offline.

| Action | Result |
| --- | --- |
| Click a target | Show photos, notes, coordinates, properties and logged sessions without moving the graph. |
| Click a gold node | Browse the constellation's members in the details panel. |
| Double-click or double-tap a node | Reveal connected targets while keeping the existing graph. You can also use **Expand selected**. |
| Read the links | Teal indicates nearby targets, purple indicates other relationships and dashed gold indicates constellation membership. |
| Drag a node or the background | Move one target or pan the graph. |
| Scroll or use + and − | Zoom. **Fit graph** brings everything back into view. |
| **Undo** or **Restart here** | Reverse an expansion or rebuild around the selected target. |
| **Use planner target** or **View in planner** | Carry your selection between the planner and graph. |

## Add your photographs

1. Select the target in **Sky graph**. Check the name above **Add photos** before attaching an image.
2. Choose **Add photos** for JPEG, PNG or WebP files. For a FITS stack, open it in **Image lab**, adjust the stretch, then return to the target and choose **Use Image lab preview**.
3. The latest photo becomes the node thumbnail. Click a gallery image to enlarge it, or switch to **My photographs** to browse photographed targets.

Photos attach to existing targets. They do not create separate catalogue entries. Eastlight saves resized JPEG copies in this browser, so keep your original files.

## Edit the graph

### Add or edit a target

1. Open **Sky graph → + Add target**. Choose a unique catalogue ID. This ID stays fixed so the planner, photos and logbook all refer to the same object.
2. Enter the name, constellation, object type and J2000 coordinates. Use decimal degrees for both coordinates. Multiply decimal hours of right ascension by 15. Enter angular size in arcminutes.
3. Choose an LP preference or leave it automatic. Use **+ Property** for details such as priority, planned integration time or a processing technique.
4. Choose **Save target**. The target joins its constellation automatically. Choose **View in planner** to check the observing window.

Select a target and choose **Edit target** to revise it. You can delete custom targets once they have no photos or observation history. Built-in targets cannot be deleted.

### Connect two objects

Select **Snowman Nebula**, open **Connections**, choose **Rosette** and enter a relationship such as “Same observing session”. Choose **Save connection → Done**. The link works in both directions. Select the relationship below the target details to follow it.

Use **Connections → Edit** to rename a relationship or **Unlink** to remove it. There is one label per pair. Gold constellation links follow the constellation field. **Undo** reverses graph expansion only. It does not undo edits.

## Privacy and backups

Coordinates are temporary unless you select **Remember in this browser**. Use **Forget location** to clear a saved site. Requesting a weather forecast sends coordinates rounded to 0.1° to Open-Meteo.

Photos, notes and observation logs are processed in the browser. The app does not upload them to this repository. Before clearing site data or moving to another browser, export all three backups. Restore the graph first so the app recognises custom IDs.

- **Sky graph → Graph & photo backups → Export graph** saves custom targets, edits, properties and connections. **Restore graph** replaces current graph edits after confirmation.
- **Logbook → Export JSON** saves sessions and planner settings. **Import JSON** replaces the current logbook and settings.
- **Sky graph → Graph & photo backups → Export photos** saves the resized photo collection. Use **Restore photos** to import it.

Graph edits persist in this browser. They do not sync between devices. The current zoom and node positions are temporary.

## Run locally

From a checkout of this repository, run `python -m http.server 8000 --bind 127.0.0.1` and open [localhost:8000](http://127.0.0.1:8000/). No build step is required. Localhost and GitHub Pages have separate browser storage.
