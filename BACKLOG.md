# vwag-table backlog

Working tracker for vwag-table. Canonical idea and design list; work is pulled from here.
Shipped items are removed once merged — this file is what's left to do, not a changelog.

## Planned

- **More map import formats** — `.dtt` and Universal VTT (`.uvtt`/`.dd2vtt`/`.df2vtt`) import
  ship today. Extend to exports from Foundry VTT, Roll20 and Owlbear Rodeo: a new parser that emits
  the shared content shape in cells, mapping walls, doors and lights into the obstacle and light
  stores. The installer is not touched.
- **Player-side stair traversal** — let player-controlled tokens traverse stairs from the
  player view, not just from the GM panel.
- **VWAG backend integration** — persist map, token, and fog state alongside campaign data,
  and resolve a token to a real creature record via its link.

## Open bugs (audit 2026-07-13, rechecked against the code 2026-12-17)

Reproduction notes live in the private audit file. For each item below, the code the defect rests
on was re-read on 2026-12-17 and is unchanged; none has been reproduced at the table since the
audit.

- **Two-finger grab of a mini on a stair traverses the whole table** — `onTouchStart` keys the
  double-tap check on the token object (`lastTokenTap`), not on `touch.identifier`, so two contacts
  on one mini count as a double tap. `tokenTraverse` moves the whole selection. Candidate fix: a
  "take stairs" button outside the mini's base in place of double-tap (needs a table playtest).
- **Player moves made while the GM roams are dropped, then overwritten** — the inbound
  `token-grab`/`token-move`/`token-drop` handlers are not gated on `ui.roaming`, so moves look up
  tokens in the prep map and miss. On return, the cached pre-roam positions are broadcast and every
  moved mini jumps back. Needs design.
- **A player window that reloads during a GM roam gets nothing** — the `player-ready` answer
  (`broadcastAssets`/`broadcastState`) returns early on `ui.roaming`, and nothing retries. Do not
  just drop the guard: live state is the prep map. Answer from the table map's cached snapshot
  (`cacheGet(ui.tableMapId)`).
- **`fitMap()` does not move the player view** — it writes `state.view` only, while other GM
  framing actions (rotate, the Follow GM checkbox) copy `view` to `playerView`. Hits `f` and every floor/map
  load (`applyFloor` fits in the image onload). The GM's red player-frame box draws from
  `state.view` while Follow GM is on, so the GM window cannot show it.
- **Map-size slider moves the grid off the printed squares** — the handler scales `grid.size` but
  not `grid.offsetX`/`offsetY` (world px), so the lattice shifts and snapping goes off-centre.
- **Fit-to-party ignores player-view rotation** — `followView` fits the party box against
  `rect.width`/`rect.height` without the 90/270 swap that `fitScaleFor` does a few lines below; at
  90° the party can be cropped top and bottom.
- **An aborted IndexedDB transaction may stall or lose saves silently** — `withStore` (db.js) has
  no `onabort`, and `openMapDatabase` has no `onblocked`/`onversionchange`. The audit says an
  abort-only abort leaves the promise unsettled, so `autosaveInFlight` stays true and every later
  autosave, including the unload flush, is skipped. Not tested: `withStore` resolves on the
  request's success, so a commit-time abort may instead resolve and drop the write without error.
  Needs a forced-abort test before the fix is designed.
- **Remote players can keep the previous floor's image** — `loadSnapshot` adopts the new `imageId`
  but keeps the old `imageData`, and the resync request fires only when `imageData` is empty. A GM
  relay outage across a floor change (the GM does not re-announce after its socket reconnects)
  leaves remote players on the old image. The local TV is unaffected.
- **`pointercancel` leaves image/PDF handles stuck to the cursor** — `image-handles.js` and
  `pdf-windows.js` end an edit only on `pointerup`; a cancelled pointer keeps resizing until the next
  click, which commits and broadcasts the result. GM side only.

## Performance / cleanup

- **Keyboard shortcuts blocked until first focus** — window `keydown` handlers don't fire until
  the page/canvas first receives focus (a click). On a fresh load, or after focus leaves the
  document, keystrokes are swallowed until you click back into the page. Pre-existing input-focus
  issue, surfaced again by the `?` overlay. Likely fix: focus the canvas on load / when a map
  becomes ready, so the keymap is live without an initial click.
- Re-author very large wall polylines into smaller segments so heavy maps stay responsive.
- Event-listener leak audit across the module split.
- A `main.js` comment in the touch setup cites a canvas `touch-action: none` that no CSS rule
  sets. Not a live bug (the drag paths call `preventDefault()`); fix the comment.
- Large-map memory handling — cap pixel/file size on load, or chunk very large maps, so the
  browser stays responsive (raised by users on big high-res maps).

## Community-requested (r/DungeonsAndDragons launch thread)

Feature asks pulled from the launch-thread feedback. Most popular asks were already shipped
(player token movement, token editing/conditions, persistent labeled AoE, initiative-token
links, lighting/LOS, bulk token import). These are the net-new ones worth considering:

- **Token manager / layers panel** — a list of placed tokens you can click to highlight on the
  map; ties into the initiative tracker.
- **Instant bulk token placement** — one step to drop all palette tokens onto the map, beyond
  the existing bulk import.
- **Auto-measure while dragging a token** — show the distance live while moving a token, keeping
  the origin square highlighted until release. Small extension of the existing path/distance trace.
- **Multi-track audio** — play ambience and a sound effect at once, with simple categories. (A
  refinement on the Lodestar music-player copy item.)
- **Animated / video map backgrounds** — support looping video maps, not just static images.
- **Grid line-thickness slider** — thicker grid lines so they don't get lost on large high-res screens.

## Deferred — needs the physical table

- **Multi-cell staircases** — a stair spanning more than one cell. Group traversal already
  works without it, so this only adds a larger trigger zone and cosmetic footprint matching.
  Revisit once the touch table and IR frame are physically set up.
- **Physical mini tracking** — a multi-pointer engine binding infrared touch contacts to
  tokens, so resting miniatures map to on-screen tokens. Build when the hardware exists.

## Lodestar features to port (with author's blessing)

Hand-ported into the modules, not merged. Ordered by value-to-effort:

1. User manual reachable from the start screen.
2. Music player (lowest — external playlists already cover this).

## Notes

- Upstream: github.com/UnclePlants/Lodestar (MIT). This fork has diverged and no longer
  merges cleanly — pull upstream improvements selectively, by hand, when worthwhile.
