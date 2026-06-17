# PROBE_RESULTS — TradingView in-page API map

Live-probed internal API paths used by this MCP. Referenced by
`src/connection.js` (`KNOWN_PATHS`). The MCP is a thin CDP bridge: every tool
runs JS in the TradingView Desktop page via `Runtime.evaluate`, so each
capability is just a path to an object on `window` plus the methods it exposes.

**Verified:** 2026-06-17 · TradingView Desktop (Electron 38.2.2 / Chrome 140) ·
via `ui_evaluate` + `tv_discover` against a live `FOREXCOM:GBPUSD` chart.

> Paths drift between TradingView builds. When a tool starts failing after a TV
> update, re-run the **Re-probe methodology** below and update `KNOWN_PATHS`.

## Verified paths (`KNOWN_PATHS`)

| Capability | Path | Status 2026-06-17 |
|---|---|---|
| chartApi | `window.TradingViewApi._activeChartWidgetWV.value()` | ✅ resolves |
| chartApi (alt) | `window.TradingViewApi.activeChart()` | ✅ resolves, returns same object |
| chartWidgetCollection | `window.TradingViewApi._chartWidgetCollection` | ✅ |
| chartApiInstance | `window.ChartApiInstance` | ✅ |
| bottomWidgetBar | `window.TradingView.bottomWidgetBar` | ✅ |
| replayApi | `window.TradingViewApi._replayApi` | ✅ |
| alertService | `window.TradingViewApi._alertService` | ❌ null in Desktop (DOM fallback) |
| model spine (data tools) | `…_activeChartWidgetWV.value()._chartWidget.model().model().dataSources()` | ✅ |

**Candidate ordering for a future resilient resolver** (`chartApi`): try
`window.TradingViewApi.activeChart()` first (public-ish accessor, more stable
across builds), then `window.TradingViewApi._activeChartWidgetWV.value()`
(internal field). Both validated equal on 2026-06-17.

> Gotcha: `tv_discover` lists only an object's **own** methods. The chart API's
> real methods live on its **prototype chain** — `tv_discover` reported only
> `_activateChart` for `chartApi`, while a prototype walk found 172 methods
> (incl. `getAllShapes`, `getShapeById`, `createShape`). Always walk the
> prototype chain when fingerprinting.

## Reading chart objects (drawings)

The chart API exposes the TradingView Charting Library shape API. **Manual
drawings are fully readable, with coordinates** (not just MCP-created ones).

Public/MCP path — used by `draw_list` / `draw_get_properties`:
- `chartApi.getAllShapes()` → `[{ id, name }]` (ALL shapes, regardless of viewport)
- `chartApi.getShapeById(id).getPoints()` → `[{ time (unix s), price }]`
- `chartApi.getShapeById(id).getProperties()` → `{ text, color, backgroundColor, linestyle, visible, ... }`

Gotchas:
- `id`/`name` live on the `getAllShapes()` entry, **not** on the object from
  `getShapeById` (carry `name` from the enumeration).
- Visibility is `getProperties().visible` or `shape.isHidden()` — **not**
  `isVisible()`/`isLocked()` (those don't exist).

Richer canonical path (the source the **Object Tree** panel binds to):
- `window.TradingViewApi.activeChart().chartModel().allLineTools()` →
  line tools with `.toolname` ("LineToolRectangle"/"LineToolTrendLine"),
  `.name()`, `.points()` → `[{ index (bar), price, time }]`.
- Verified `=== activeChart().chartModel()` (the panel's `viewModel._model`).
- Note: `chartApi.model` does **not** exist; use `chartModel()` / `chartWidget()`.

One-pass enumerate-all (validated):
```js
(function(){
  var api = window.TradingViewApi._activeChartWidgetWV.value();
  return api.getAllShapes().map(function(s){
    var r = { id: s.id, name: s.name };
    try { var shp = api.getShapeById(s.id);
      r.points = shp.getPoints();
      var p = shp.getProperties();
      r.text = p && p.text; r.visible = p && p.visible;
    } catch(e){ r.err = e.message; }
    return r;
  });
})()
```

## Known bug (fixed here)

`src/core/drawing.js`: `listDrawings`/`getProperties`/`removeOne`/`clearAll`
called bare `getChartApi()`/`evaluate()` while connection.js is imported under
`_getChartApi`/`_evaluate`. Only `drawShape` was wired through `_resolve(_deps)`
(DI refactor `f23eb1b`), so the other four threw
`ReferenceError: getChartApi is not defined` at runtime — breaking `draw_list`,
`draw_get_properties`, `draw_remove_one`, `draw_clear`. Fixed by routing all
four through `_resolve(_deps)`.

## Re-probe methodology (after a TV update breaks a path)

Read-only console work in the live page (via `ui_evaluate`):

1. **Find the page target:** `GET http://localhost:9222/json/list` → the `page`
   whose `url` matches `tradingview.com/chart`.
2. **Confirm the root:** `typeof window.TradingViewApi` and
   `Object.keys(window.TradingViewApi)`. If `_activeChartWidgetWV` /
   `activeChart` is gone, that's the break.
3. **Prototype method dump + reachability** (the workhorse probe):
   ```js
   (function(){
     var api = window.TradingViewApi._activeChartWidgetWV.value();
     if(!api) return {error:"api not resolved"};
     var fn={}, o=api, d=0;
     while(o && d<20){ Object.getOwnPropertyNames(o).forEach(function(n){
       try{ if(typeof api[n]==='function') fn[n]=true; }catch(e){} });
       o=Object.getPrototypeOf(o); d++; }
     var reach={}; ['getAllShapes','getShapeById','createShape','removeEntity',
       'chartModel','chartWidget'].forEach(function(k){
       try{reach[k]=typeof api[k];}catch(e){reach[k]='err';} });
     return { fnCount: Object.keys(fn).length,
       fnNames: Object.keys(fn).sort(), reachability: reach };
   })()
   ```
4. **Capability fingerprints:** drawings need `getAllShapes`+`createShape`;
   studies need `getStudyById`; bars need `model().mainSeries().bars()`;
   pine graphics need `source._graphics._primitivesCollection.dwg*` Maps.
5. **Find the panel's own accessor (most reliable):** open the Object Tree
   panel (`[data-name="object_tree"]`), grab `.tree-*` node, read its
   `__reactFiber$*`, climb `fiber.return` to the component holding `viewModel`,
   then `viewModel._model` → `allLineTools()` / `dataSources()`. This is the
   accessor TradingView itself uses, so it survives renames of the public API.
6. **Validate end-to-end** (`draw list` CLI / `draw_list` tool), then freeze the
   confirmed path(s) into `KNOWN_PATHS` and update this file's verified date.
