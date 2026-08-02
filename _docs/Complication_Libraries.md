# androidx.wear.watchface complications — library reference

Factual notes on how the AndroidX watch-face complication libraries actually behave, taken by
reading the real published sources, not the online documentation. Written to be useful with **no
context from any particular feature**: nothing here is specific to AndroidAPS, the Custom watch
face (CWF), or its JSON format. Design decisions and CWF JSON key mappings belong in
`CWF_ComplicationSlotsPrompt.md`, not here.

## Versions checked

| Artifact | Version | Source of truth |
|---|---|---|
| `androidx.wear.watchface:watchface` | **1.2.1** | `watchface-1.2.1-sources.jar` |
| `androidx.wear.watchface:watchface-complications` | **1.3.0** | `watchface-complications-1.3.0-sources.jar` |
| `androidx.wear.watchface:watchface-complications-data` | **1.3.0** | `watchface-complications-data-1.3.0-sources.jar` |
| `androidx.wear.watchface:watchface-complications-rendering` | **1.2.1** | `watchface-complications-rendering-1.2.1-sources.jar` |
| `androidx.wear.watchface:watchface-style` | **1.2.1** | `watchface-style-1.2.1-sources.jar` |

All sources jars are already in the Gradle cache; extract with:

```
unzip -o <sources.jar> -d <dir>
# e.g. ~/.gradle/caches/modules-2/files-2.1/androidx.wear.watchface/
#        watchface-complications-rendering/1.2.1/<hash>/watchface-complications-rendering-1.2.1-sources.jar
```

Note the rendering sources jar contains the **internal** classes too (`ComplicationRenderer.java`,
`TextRenderer.java`, `utils/*LayoutHelper.java`) — no decompiling needed for any of the findings
below.

> **API details move between versions.** Every entry below records the version it was checked
> against. Line numbers are for the sources jar of that exact version.

## How to maintain this file

**Living document, append-and-correct.** Any session that reads these libraries' sources for any
reason — even incidentally, even a single property — adds or corrects an entry here before moving
on. Two rules:

- Every claim carries a `file:line` reference and the version checked. No paraphrasing from memory
  and no claims sourced from a previous conversation's summary.
- If a later check contradicts an earlier entry, **flag the discrepancy and keep both**, tagged
  with their versions. Do not silently overwrite — a difference between versions is itself the
  finding worth recording.

---

## `ComplicationSlot` (watchface 1.2.1, `androidx/wear/watchface/ComplicationSlot.kt`)

### Runtime-mutable vs fixed at creation

The distinction matters because `createComplicationSlotsManager()` runs **once per `Engine`
instance**, so anything fixed at creation stays fixed for the life of that engine.

Declared `public var` but with an **`internal` setter** — readable by app code, *not* writable:

| Property | Line | Notes |
|---|---|---|
| `complicationSlotBounds` | 887–897 | `@UiThread get` / `@UiThread internal set`; setter `require`s `boundsType != BACKGROUND`, and sets `complicationBoundsDirty` (879) |
| `enabled` | 902–911 | getter is `@JvmName("isEnabled")`; sets `enabledDirty` (899) |
| `defaultDataSourcePolicy` | 919–928 | |
| `defaultDataSourceType` | 936–945 | `@Deprecated` in favour of `DefaultComplicationDataSourcePolicy.systemDataSourceFallbackDefaultType` |
| `accessibilityTraversalIndex` | 954–964 | setter `require`s `>= 0` |
| `nameResourceId` | 974–984 | |
| `screenReaderNameResourceId` | 994–1003 | |

The **only writers of these setters anywhere in the library** are in `ComplicationSlotsManager`:

- `ComplicationSlotsManager.kt:155-156` — `init`, restoring each slot's initial config.
- `ComplicationSlotsManager.kt:225-232` — `applyComplicationSlotsStyleCategoryOption`, applying a
  `ComplicationSlotsUserStyleSetting` option's overlays.

So **the one supported way to change a slot's bounds or enabled state at runtime is a user-style
change** driven by a `ComplicationSlotsUserStyleSetting` (see that section below for its
constraint).

Genuinely app-writable at runtime: `configExtras` (412–417) — plain `public set`, and its setter
notifies `complicationSlotsManager.configExtrasChangeCallback`.

Immutable `val`s fixed by the builder: `id` (384), `boundsType` (386), `canvasComplicationFactory`
(388), `supportedTypes` (389), `initiallyEnabled` (392), `fixedComplicationDataSource` (394),
`tapFilter` (395).

### Data

- `complicationData: StateFlow<ComplicationData>` — 1043, public read-only flow. Written only by
  internal `setComplicationData` (1057) / `init` (1280).
- `isActiveAt(instant)` — 1194–1201. Returns false for `NO_DATA`, `NO_PERMISSION`, `EMPTY`, else
  checks `validTimeRange`.

### Builder / factory methods

| Factory | Line | `boundsType` | Tap filter |
|---|---|---|---|
| `createRoundRectComplicationSlotBuilder` | 519–535 | `ROUND_RECT` | **hard-coded** `RoundRectComplicationTapFilter()` (533) |
| `createBackgroundComplicationSlotBuilder` | 556–571 | `BACKGROUND` | hard-coded `BackgroundComplicationTapFilter()` (569); bounds forced to the full unit square (568) |
| `createEdgeComplicationSlotBuilder` | 603–620 | `EDGE` | **caller-supplied** `ComplicationTapFilter` (609) |
| `createEdgeComplicationSlotBuilder` (+`BoundingArc`) | 643–675 | `EDGE` | defaults to a `boundingArc.hitTest` filter (650–664); `@ComplicationExperimental` |

There is **no `Builder.setTapFilter`** — the filter is a private `Builder` constructor parameter
(705) that only these factories supply. Choosing a custom tap filter therefore means choosing
`EDGE`, which costs two things, both documented in the library itself:

- `ComplicationSlot.kt:582-583` — *"Note hit detection in an editor for `ComplicationSlot`s created
  with this method is not supported."*
- `CanvasComplicationDrawable.drawHighlight` only draws for `ROUND_RECT`
  (`CanvasComplicationDrawable.kt:140-143`), so an `EDGE` slot gets no selection highlight unless
  the renderer overrides it (`ComplicationSlot.kt:579-580` says as much).

`Builder.initiallyEnabled` defaults to `true` (710); `Builder.setEnabled` at 779.

### Rendering entry points

```kotlin
// ComplicationSlot.kt:1211-1218
public fun render(canvas: Canvas, zonedDateTime: ZonedDateTime, renderParameters: RenderParameters) {
    val bounds = computeBounds(Rect(0, 0, canvas.width, canvas.height))
    renderer.render(canvas, bounds, zonedDateTime, renderParameters, id)
}
```

- `renderer: CanvasComplication` — **`public val`**, 423–434, created lazily from
  `canvasComplicationFactory`. KDoc: *"can't be used until after `WatchFaceService.createWatchFace`
  has completed"* (420–422).
- `renderHighlightLayer` — 1230–1272. Returns early for `fixedComplicationDataSource` (1237–1239),
  then dispatches on `renderParameters.highlightLayer?.highlightedElement`:
  `AllComplicationSlots` → always draw, `ComplicationSlot` → draw if `id` matches, `UserStyle` /
  `null` → nothing.
- `computeBounds(screen, complicationType, applyMargins)` — 1295–1321,
  `@RestrictTo(LIBRARY_GROUP)`. Converts unit-square bounds to pixels, optionally expanding by the
  per-type margins, then intersects with the unit square. Adds `0.5f` before `toInt()` to round
  rather than truncate (1314–1320).

### Tap filters

- `ComplicationTapFilter.hitTest(slot, screenBounds, x, y, includeMargins)` — 176–182; the
  4-argument overload is `@Deprecated` (193–202).
- `RoundRectComplicationTapFilter` — 208–216. Body is exactly
  `complicationSlot.computeBounds(screenBounds, includeMargins).contains(x, y)`.
- `BackgroundComplicationTapFilter` — 221–229. Always returns `false` (background complications are
  not tappable).

---

## `ComplicationSlotBounds` (watchface-complications 1.3.0, `androidx/wear/watchface/complications/ComplicationSlotBounds.kt`)

- Primary constructor takes **two** maps: `perComplicationTypeBounds` (53) and
  `perComplicationTypeMargins` (54), both keyed by `ComplicationType`.
- Convenience constructor: `@JvmOverloads constructor(bounds: RectF, margins: RectF = RectF())`
  (100–107) — applies the same rect to every `ComplicationType`.
- **Margins are a tap-area concept only.** KDoc, line 50: *"complication margins for tap detection
  (doesn't affect rendering)."* This is the supported way to make a slot's tap target larger than
  its drawn area.
- `init` validates that both maps contain an entry for every `ComplicationType` (109–119). Bounds
  are fractional/unit-square, canvas-relative — there is no validation forbidding an empty rect.

---

## `ComplicationSlotsManager` (watchface 1.2.1, `androidx/wear/watchface/ComplicationSlotsManager.kt`)

- `complicationSlots: Map<Int, ComplicationSlot>` — 95, public.
- `init` — 197; restores each slot's `InitialComplicationConfig` (104) then applies the current
  style option (173).
- `applyComplicationSlotsStyleCategoryOption(styleOption)` — 225–232; for each slot, bounds and
  `enabled` become `override?.… ?: initialConfig.…`, i.e. an option that omits a slot resets it to
  its creation-time value.

### Tap routing — reads cached bounds only

```kotlin
// ComplicationSlotsManager.kt:409-429
public fun getComplicationSlotAt(@Px x: Int, @Px y: Int): ComplicationSlot? =
    findLowestIdMatchingComplicationOrNull { it.enabled && it.tapFilter.hitTest(…, includeMargins = false) }
        ?: findLowestIdMatchingComplicationOrNull { it.enabled && it.tapFilter.hitTest(…, includeMargins = true) }
```

Two passes: without margins first (KDoc, 402–403: *"should be no overlaps"*), then with margins
(*"overlaps are possible"*), lowest slot id winning (435–443).

**Consequence worth knowing:** the chain `getComplicationSlotAt` → `tapFilter.hitTest` →
`RoundRectComplicationTapFilter` → `computeBounds` reads the slot's **cached
`complicationSlotBounds`**. It never sees bounds passed to a render call. So a watch face that
paints a complication somewhere other than its declared bounds (see the per-invocation render path
below) still has it *tapped* at the declared bounds, and none of that chain is overridable for
`ROUND_RECT`.

- `onComplicationSlotSingleTapped(id)` — 466–493. If the data type is `NO_PERMISSION` it launches
  `ComplicationHelperActivity.createPermissionRequestHelperIntent` (470–481); otherwise it does
  `data.tapAction?.send()` inside a `try/catch (CanceledException)` (484–490), then notifies
  `complicationListeners`. The data it reads is `slot.renderer.getData()` (468), not the slot's
  `complicationData` flow.
- `onComplicationsUpdated()` — 246–299. Builds `activeKeys` from **only the slots where
  `complication.enabled` is true** (261–262) and, when `enabledDirty`, calls
  `watchFaceHostApi.setActiveComplicationSlots(activeKeys)` (297–299).
  **A disabled slot therefore receives no complication data from the system at all** — relevant
  because `enabled` cannot be raised later from app code.
- `getComplicationsState(screenBounds)` — 501–522; reports each slot's `computeBounds` with and
  without margins (509–510) plus its `enabled` flag (522) — this is what an editor sees.

---

## `CanvasComplication` (watchface 1.2.1, `androidx/wear/watchface/ComplicationSlot.kt:67-160`)

The rendering interface. **Bounds are a per-call parameter, not state:**

```kotlin
// ComplicationSlot.kt:95-102
@UiThread
public fun render(
    canvas: Canvas,
    bounds: Rect,
    zonedDateTime: ZonedDateTime,
    renderParameters: RenderParameters,
    slotId: Int
)
```

Its own KDoc (83–87) is explicit that the caller chooses the geometry: *"Draws the complication …
into the canvas **with the specified bounds** … The width and height will be the same as that
computed by computeBounds but the translation and canvas size may differ."*

Other members: `onRendererCreated(renderer)` `@WorkerThread`, default no-op (81); `drawHighlight`
(116–122, plus an `@ComplicationExperimental` `BoundingArc` overload at 136–145 that delegates to
it); `getData()` (148); `loadData(complicationData, loadDrawablesAsynchronous)` (159).

**`ComplicationSlot.render()` is only a thin wrapper** that fills `bounds` in from the slot's own
cached value (1216–1217, quoted above). Calling `slot.renderer.render(canvas, myBounds, …)`
directly is the intended way to render at caller-chosen geometry, not a workaround — the library
does exactly that in its own editor-preview path: `WatchFace.kt:1207` `renderComplicationToBitmap`
calls `slot.renderer.render(...)` at 1240 and 1262.

### Where the framework dispatches taps

`WatchFace.kt:1127-1157` (`WatchFaceImpl.onTapCommand`, internal):

1. `tappedComplication = complicationSlotsManager.getComplicationSlotAt(x, y)` (1128–1129).
2. `tapListener?.onTapEvent(tapType, tapEvent, tappedComplication)` (1130) — the watch face's
   listener is informed **but cannot veto**; the framework proceeds regardless.
3. On `TapType.UP`, `complicationSlotsManager.onComplicationSlotSingleTapped(id)` (1147); on
   `TapType.DOWN`, `onTapDown` (1152).

A `TapListener` is installed via `WatchFace.setTapListener` (514) and stored at 121.

---

## `CanvasComplicationDrawable` (rendering 1.2.1, `androidx/wear/watchface/complications/rendering/CanvasComplicationDrawable.kt`)

The `CanvasComplication` implementation that draws via `ComplicationDrawable`.

- `render` — 109–131. Returns immediately unless
  `renderParameters.watchFaceLayers.contains(WatchFaceLayer.COMPLICATIONS)` (116–118), then sets
  `drawable.isInAmbientMode`, **`drawable.bounds = bounds`** (121), `drawable.currentTime`,
  `drawable.isHighlighted`, and calls `drawable.draw(canvas)`. Bounds are re-applied on **every**
  invocation, so there is no cached-geometry state to fight.
- `isHighlighted` is derived from `renderParameters.lastComplicationTapDownEvents[slotId]` against
  `COMPLICATION_HIGHLIGHT_DURATION_MS = 300L` (58, 123–129).
- `drawHighlight` — 133–143. Draws **only** when `boundsType == ROUND_RECT` (140), via
  `ComplicationHighlightRenderer` built with `EXPANSION_DP = 6.0f` and `STROKE_WIDTH_DP = 3.0f`
  (60–61, 64–77).
- `drawable` is a `public var` (95–107); assigning a new one re-points the `Drawable.Callback`,
  copies the old `complicationData` across (*"otherwise the complication will be blank until the
  next update"*, 101–103) and re-applies the low-bit/burn-in flags.
- `loadData` — 162–169, `@CallSuper`; stores `_data` and calls
  `drawable.setComplicationData(complicationData, loadDrawablesAsynchronous)`.

---

## `ComplicationStyle` (rendering 1.2.1, `androidx/wear/watchface/complications/rendering/ComplicationStyle.kt`)

Flat property bag. Every setter sets an internal `isDirty` flag (105–107) which
`ComplicationDrawable.updateStyleIfRequired` (696–703) uses to push changes into the renderer.
Full property surface, re-derived property by property:

| Property | Line | Default | Default source |
|---|---|---|---|
| `backgroundColor: Int` | 38 | `Color.BLACK` — **opaque** | `BACKGROUND_COLOR_DEFAULT`, 319 |
| `backgroundDrawable: Drawable?` | 45 | `null` | inline |
| `textColor: Int` | 52 | `Color.WHITE` | `PRIMARY_COLOR_DEFAULT`, 313 |
| `titleColor: Int` | 63 | `Color.LTGRAY` | `SECONDARY_COLOR_DEFAULT`, 316 |
| `textTypeface: Typeface` | 70 | `Typeface.create("sans-serif-condensed", NORMAL)` | `TYPEFACE_DEFAULT`, 331 |
| `titleTypeface: Typeface` | 74 | same as above | `TYPEFACE_DEFAULT`, 331 |
| `textSize: Int` `@Px` | 159 (field 77) | `Int.MAX_VALUE` | `TEXT_SIZE_DEFAULT`, 328 |
| `titleSize: Int` `@Px` | 167 (field 79) | `Int.MAX_VALUE` | `TEXT_SIZE_DEFAULT`, 328 |
| `imageColorFilter: ColorFilter?` | 143 (field 81) | `null` | inline |
| `iconColor: Int` | 151 (field 83) | `Color.WHITE` | `PRIMARY_COLOR_DEFAULT`, 313 |
| `borderColor: Int` | 175 (field 85) | `Color.WHITE` | `BORDER_COLOR_DEFAULT`, 325 |
| `borderStyle: Int` | 183 (field 87) | **`BORDER_STYLE_SOLID`** | inline at 87 |
| `borderDashWidth: Int` `@Px` | 196 (field 89) | `3` | `DASH_WIDTH_DEFAULT`, 334 |
| `borderDashGap: Int` `@Px` | 204 (field 91) | `3` | `DASH_GAP_DEFAULT`, 337 |
| `borderRadius: Int` `@Px` | 217 (field 93) | **`Int.MAX_VALUE`** | `BORDER_RADIUS_DEFAULT`, 346 (public) |
| `borderWidth: Int` `@Px` | 225 (field 95) | `1` | `BORDER_WIDTH_DEFAULT`, 340 |
| `rangedValueRingWidth: Int` `@Px` | 233 (field 97) | `2` | `RING_WIDTH_DEFAULT`, 343 |
| `rangedValuePrimaryColor: Int` | 241 (field 99) | `Color.WHITE` | `PRIMARY_COLOR_DEFAULT`, 313 |
| `rangedValueSecondaryColor: Int` | 249 (field 101) | `Color.LTGRAY` | `SECONDARY_COLOR_DEFAULT`, 316 |
| `highlightColor: Int` | 257 (field 103) | `Color.LTGRAY` | `HIGHLIGHT_COLOR_DEFAULT`, 322 |

That is the complete `public var` surface — 20 properties, verified by scanning every member
declaration in the file, not just the ones grepped for by name.

Also: `setTextTypeface(Typeface)` (269) and `setTitleTypeface(Typeface)` (279) — plain setter
aliases for the corresponding `var`s. `borderStyle`'s setter sanitises anything that isn't
`SOLID`/`DASHED` to `BORDER_STYLE_NONE` (186–194). Constants: `BORDER_STYLE_NONE = 0` (300),
`BORDER_STYLE_SOLID = 1` (303), `BORDER_STYLE_DASHED = 2` (310). Copy constructor at 111–133.

Not app-callable: `asTinted(tintColor)` (283–296) is `@RestrictTo(RestrictTo.Scope.LIBRARY)`. It
returns a copy with `backgroundColor`, `borderColor`, `highlightColor`, `iconColor`, both
ranged-value colours, `textColor` and `titleColor` all passed through the internal `tint()` helper
(349) — i.e. the library's own low-bit/tinted-ambient transformation. Listed here only so a future
reader doesn't mistake it for available API.

**Defaults that surprise people** (all confirmed above): the background is opaque black, and a
1 px solid white border is drawn unless `borderStyle` is set to `NONE`. Neither is inherited from
the watch face.

**`textSize` / `titleSize` are upper bounds, not exact sizes.** `ComplicationRenderer` feeds them
straight to `Paint.setTextSize` (1342, 1356), but `TextRenderer` then clamps to
`min(height / maxLines, paint.textSize)` and shrinks in `TEXT_SIZE_STEP_SIZE` decrements until the
text fits (`TextRenderer.java:365-380`; class KDoc at 53: *"shrinking the text size if necessary to
make the characters fit"*). The `Int.MAX_VALUE` default is therefore "as large as the box allows".

---

## `ComplicationDrawable` (rendering 1.2.1, `androidx/wear/watchface/complications/rendering/ComplicationDrawable.kt`)

Extends `android.graphics.drawable.Drawable`, so `bounds` comes from `Drawable`.

| Member | Line | Default / notes |
|---|---|---|
| `activeStyle: ComplicationStyle` | 188 | `val` — **two independent style slots**, one for interactive, one for ambient |
| `ambientStyle: ComplicationStyle` | 191 | `val` |
| `context: Context?` | 178 | `null`; most operations throw without it — `assertInitialized()` (712–717) |
| `currentTime: Instant` | 204 | `Instant.EPOCH` |
| `isInAmbientMode: Boolean` | 207 | `false` — selects which style slot is used |
| `isLowBitAmbient: Boolean` | 213 | `false` |
| `isBurnInProtectionOn: Boolean` | 219 | `false` |
| `isHighlighted: Boolean` | 228 | `false` |
| `isRangedValueProgressHidden: Boolean` | 559 | `false`; suppresses the ring for `RANGED_VALUE` data |
| `complicationData: ComplicationData` | 605 | `NoDataComplicationData()` |
| `highlightDuration: Long` | 689 | field initialiser is `0`, but `setContext` overwrites it from the `complicationDrawable_highlightDurationMs` resource (294–296), so the effective default is the documented 300 ms. `0` disables highlighting (676). **Field initialiser and KDoc disagree — the resource wins whenever a context is attached.** |
| `noDataText: CharSequence?` | 719 | `null` → renders empty text; setter copies the sequence |
| `setComplicationData(data, loadDrawablesAsync)` | 572 | see below |
| `onTap(x, y)` | 629 | |
| `setContext(context)` | 284 | |
| `getDrawable(context, id)` | 737 | companion; inflates from XML |

Constructors: no-arg (234, creates two fresh styles), `(Context)` (245), and a copy constructor
(249) that deep-copies both styles and most flags but forces `isHighlighted = false`.

### Inherited `Drawable` members it overrides — two of them throw

Easy to miss when treating this as a style bag; found by scanning every declaration in the file.

| Override | Line | Behaviour |
|---|---|---|
| `draw(canvas)` | 511–522 | `assertInitialized()`, then `updateStyleIfRequired()`, then delegates to the internal `ComplicationRenderer` with `currentTime` / `isInAmbientMode` / `isLowBitAmbient` / `isBurnInProtectionOn` / `isHighlighted` |
| `setAlpha(alpha)` | 529–531 | **throws `UnsupportedOperationException`** — *"setAlpha is not supported in ComplicationDrawable"* |
| `setColorFilter(colorFilter)` | 539–543 | **throws `UnsupportedOperationException`**; KDoc directs you to `ComplicationStyle.imageColorFilter` instead (534–537). This is why that style property exists |
| `getOpacity()` | 545–546 | returns `PixelFormat.OPAQUE`, but is `@Deprecated("This method is no longer used in graphics optimizations")` — so it does *not* mean a transparent `backgroundColor` fails to render |
| `onBoundsChange(bounds)` | 548–550 | `protected`; forwards the new bounds to the internal renderer |
| `inflate(...)` | 466 | XML inflation path; `inflateAttributes` (310) / `inflateStyle` (317) read `R.styleable.ComplicationDrawable` |

`bounds` itself is plain inherited `Drawable` state, which is what `CanvasComplicationDrawable.render`
assigns on every call.

### `setComplicationData`'s async branch replaces the renderer object

`ComplicationDrawable.kt:572-599`. This is a real trap:

```kotlin
if (loadDrawablesAsync) {
    // Calling nextRenderer.setComplicationData() causes it to render as blank until the
    // async load has completed. To mask this we delay applying the update until the load
    // has completed.
    val nextRenderer = ComplicationRenderer(this.context, activeStyle, ambientStyle)
    …
    nextRenderer.setOnInvalidateListener { complicationRenderer = nextRenderer; … }
    nextRenderer.setComplicationData(complicationData.asWireComplicationData(), true)
} else {
    complicationRenderer?.setComplicationData(complicationData.asWireComplicationData(), false)
}
```

The public `complicationData` field is updated immediately (585) but on the async path a **second**
`ComplicationRenderer` is built and only swapped into `complicationRenderer` from the
`setOnInvalidateListener` callback (591–596). Until that callback fires, the renderer actually
being drawn still holds its previous (possibly empty) data — so every externally observable signal
can report correct data while nothing is painted. Passing `loadDrawablesAsync = false` puts the
data into the live renderer synchronously.

---

## `ComplicationRenderer` (rendering 1.2.1, `androidx/wear/watchface/complications/rendering/ComplicationRenderer.java`) — internal

### Content is inset from the declared bounds, proportional to `borderRadius`

This is why complication content can render far smaller than the bounds given to it.

```java
// ComplicationRenderer.java:972-979
private int getBorderRadius(ComplicationStyle currentStyle) {
    if (mBounds.isEmpty()) return 0;
    return Math.min(Math.min(mBounds.height(), mBounds.width()) / 2, currentStyle.getBorderRadius());
}
```

```java
// LayoutUtils.java:128-132
public static void getInnerBounds(@NonNull Rect outRect, @NonNull Rect inRect, float radius) {
    outRect.set(inRect);
    int padding = (int) Math.ceil((Math.sqrt(2.0f) - 1.0f) * radius);
    outRect.inset(padding, padding);
}
```

`getInnerBounds` is called with `Math.max(getBorderRadius(mActiveStyle), getBorderRadius(mAmbientStyle))`
at `ComplicationRenderer.java:1076-1079` and again at `1475-1478`; text bounds are then
intersected with the result (1081–1086).

Doing the arithmetic with the **default** `borderRadius` of `Int.MAX_VALUE`
(`ComplicationStyle.kt:346`): the radius saturates at half the shorter edge, so
`padding = ceil(0.4142 × edge/2) ≈ 0.207 × edge` **per side**, leaving an inner box of roughly
**58.6 % of the declared edge**. For square `SHORT_TEXT` bounds with an icon, the text then gets
the bottom half of the central square of *that* — on the order of 29 % of the declared height.

Both style slots matter: because of the `max(...)`, setting `borderRadius` on `activeStyle` alone
has no effect on the inset while `ambientStyle` keeps the default.

Other confirmed details: `ComplicationStyle.textSize`/`titleSize` are applied via
`mPrimaryTextPaint.setTextSize(style.getTextSize())` (1342) and
`mSecondaryTextPaint.setTextSize(style.getTitleSize())` (1356). `setBounds(Rect)` at 356.

---

## `LayoutUtils` (rendering 1.2.1, `androidx/wear/watchface/complications/rendering/utils/LayoutUtils.java`) — internal

| Helper | Line | Behaviour |
|---|---|---|
| `WIDE_RECTANGLE_MINIMUM_ASPECT_RATIO` | 34 | `2.0f` |
| `isWideRectangle(bounds)` | 40–42 | `width > height * 2.0f` |
| `getLeftPart` / `getRightPart` | 49–64 | splits off a leading square / the remainder |
| `getTopHalf` / `getBottomHalf` | 67–74 | exact halves |
| `getCentralSquare` | 80–87 | largest centred square that fits |
| `scaledAroundCenter` | 93–100 | scales edges by a fraction, centre fixed |
| `fitSquareToBounds` | 103–122 | |
| `getInnerBounds` | 128–132 | the `(√2 − 1) × radius` inset, above |

## `ShortTextLayoutHelper` (rendering 1.2.1, `.../utils/ShortTextLayoutHelper.java`) — internal

Layout for `SHORT_TEXT`. **All of it is framework-decided from the data present and the bounds'
aspect ratio — none of it is provider-driven or configurable.**

- **Icon placement** (`getIconBounds`, 45–60): if `isWideRectangle` → the left square part of the
  bounds; otherwise → the central square, then its **top half**, then the central square of that.
  `getSmallImageBounds` (63–78) is identical. So icon-beside-text vs icon-above-text is purely a
  function of whether the bounds are wider than 2:1.
- **An icon suppresses the title entirely** (`getShortTitleBounds`, 135–143): returns an *empty*
  rect when `hasIcon() || !hasShortTitle()`; otherwise the title gets the bottom half of the bounds.
- **Text placement** (`getShortTextBounds`, 105–121): with an icon → right part (wide) or bottom
  half of the central square (not wide); with a title and no icon → top half; text only → the full
  bounds.
- Gravity/alignment: `getShortTextGravity` (94–102) is `BOTTOM` when a title is shown without an
  icon, else `CENTER_VERTICAL`; `getShortTitleGravity` is always `TOP` (130–132);
  `getShortTextAlignment` (82–91) is `ALIGN_NORMAL` only for a wide rectangle with an icon, else
  `ALIGN_CENTER`.

Sibling helpers exist per type and were not read in detail: `LongTextLayoutHelper`,
`RangedValueLayoutHelper`, `IconLayoutHelper`, `SmallImageLayoutHelper`,
`LargeImageLayoutHelper`, plus the base `LayoutHelper`.

---

## `ComplicationSlotsUserStyleSetting` (watchface-style 1.2.1, `androidx/wear/watchface/style/UserStyleSetting.kt`)

**This is the only supported way to change a `ComplicationSlot`'s bounds or enabled state at
runtime**, because both setters are `internal` (see the `ComplicationSlot` section). A new
`ComplicationSlotsOption` is applied by
`ComplicationSlotsManager.applyComplicationSlotsStyleCategoryOption`
(`ComplicationSlotsManager.kt:225-232`) whenever the selected option changes (173, 188).

### Constructors — which are usable

Several overloads per class, and the *supported* one is not always the one that looks most
convenient. Annotations checked individually.

`ComplicationSlotsUserStyleSetting` (class at 927):

| Ctor | Line | Status |
|---|---|---|
| `(id, displayNameInternal: DisplayText, descriptionInternal: DisplayText, icon, …)` | 928–951 | internal base ctor, not callable |
| `(id, displayName: CharSequence, description: CharSequence, icon, complicationConfig, affectsWatchFaceLayers, defaultOption, watchFaceEditorData)` | 1262 | `@JvmOverloads` **`@RestrictTo(LIBRARY_GROUP)`** |
| `(id, resources, @StringRes displayNameResourceId, @StringRes descriptionResourceId, icon, complicationConfig: List<ComplicationSlotsOption>, affectsWatchFaceLayers: Collection<WatchFaceLayer>, defaultOption = complicationConfig.first(), watchFaceEditorData = null)` | 1307–1326 | `@JvmOverloads`, **plain public — the supported one** |

Its `init` block `require`s that `affectedWatchFaceLayers` contains
`WatchFaceLayer.COMPLICATIONS` (947–950), so that layer must always be passed.

`ComplicationSlotsOption` (class at 1452, extends `Option`):

| Ctor | Line | Status |
|---|---|---|
| `(id, displayName: CharSequence, screenReaderName: CharSequence, icon, complicationSlotOverlays, watchFaceEditorData)` | 1507–1521 | `@JvmOverloads` **`@RestrictTo(LIBRARY_GROUP)`** |
| `(id, resources, @StringRes displayNameResourceId, icon, complicationSlotOverlays, watchFaceEditorData)` | 1544–1558 | **`@Deprecated`** — *"Use a constructor that sets the screenReaderNameResourceId"* |
| `(id, resources, @StringRes displayNameResourceId, @StringRes screenReaderNameResourceId, icon, complicationSlotOverlays: Collection<ComplicationSlotOverlay>, watchFaceEditorData = null)` | 1588–1604 | `@JvmOverloads`, **plain public — the supported one** |

Both public ctors take `Resources` + `@StringRes` ids rather than `CharSequence`, so using this API
requires string resources even when the text is never user-visible.

An option whose `complicationSlotOverlays` is **empty** is documented as meaning *"the net result is
the initial complication configuration"* (KDoc ~1500) — i.e. a harmless no-op option, useful as the
schema's mandatory default.

`ComplicationSlotOverlay` (class at 974):

| Ctor | Line | Status |
|---|---|---|
| `(complicationSlotId: Int, enabled: Boolean? = null, complicationSlotBounds: ComplicationSlotBounds? = null, accessibilityTraversalIndex: Int? = null, nameResourceId: Int? = null, screenReaderNameResourceId: Int? = null)` | 974–991 | primary, **plain public — the supported one** |
| `(complicationSlotId, enabled, complicationSlotBounds, accessibilityTraversalIndex)` | 1002–1020 | **`@Deprecated`** (`DeprecationLevel.WARNING`) in favour of the 6-arg primary |
| `Builder(complicationSlotId)` | 1037 | public builder alternative |

Every override field is nullable and *"If null then no changes are made"* (KDoc 956–973), so one
overlay can change bounds only, `enabled` only, or both. `init` `require`s
`nameResourceId != 0` and `screenReaderNameResourceId != 0` (992–995) — note it rejects `0`, not
`null`.

### How a style change reaches the slots

`ComplicationSlotsManager.listenForStyleChanges(coroutineScope)` — 165–193,
`@RestrictTo(LIBRARY_GROUP)` `@WorkerThread`, called by the library at
`WatchFaceService.kt:2211` with the **UI-thread** scope. It resolves the current option via
`UserStyleSchema.findComplicationSlotsOptionForUserStyle(userStyle)` (public,
`CurrentUserStyleRepository.kt:693-699`), applies it once up front (173), then `collect`s
`currentUserStyleRepository.userStyle` and re-applies **only when
`previousOption != newlySelectedOption`** (183–190). A `null` new option triggers
`applyInitialComplicationConfig()` (187).

> ⚠ **Trap:** `UserStyleSetting.Option.equals` compares **`id` and nothing else**
> (`UserStyleSetting.kt:679-686`; `Option.Id` wraps a `ByteArray` compared with `contentEquals`,
> 609–638). Two options carrying *different* overlays but the same `Id` are equal, so the
> `previousOption != newlySelectedOption` guard skips them and the new bounds are **silently never
> applied**. Any code pushing successive options must give each one a distinct `Id`.

### The two `Id` types have different shapes and limits

| Type | Line | Backing value | `MAX_LENGTH` | Equality |
|---|---|---|---|---|
| `UserStyleSetting.Id` | 284–308 | `String` | **40**, enforced by `init` `require` (290–295) | `value == other.value` (297–304) |
| `UserStyleSetting.Option.Id` | 609–648 | `ByteArray`, plus a secondary ctor taking `String` and calling `encodeToByteArray()` (614) | **1024** (628), *not* enforced by an `init` block in this class | `value.contentEquals` (631–635), `hashCode` = `contentHashCode` (637–638) |

`Option.Id`'s KDoc (618–627) asks for ids *"ideally under 10 bytes"* because the `UserStyleSchema`
and its settings are sent over Bluetooth to the companion phone during editing. Note the same KDoc
refers to `UserStyle.MAXIMUM_SIZE_BYTES`, but **no such declaration exists anywhere in
watchface-style 1.2.1** — the only occurrence in the whole artifact is that KDoc reference
(`UserStyleSetting.kt:624`). Treat the "maximum UserStyle size" as undocumented in this version
rather than assuming a specific limit.

`Option.toString()` decodes the byte array back to a string, falling back to `ByteArray.toString()`
on failure (642–648) — handy when logging.

### `UserStyle` / `MutableUserStyle` — construction and validation

`UserStyle` (`CurrentUserStyleRepository.kt`) constructors: public `(Map<UserStyleSetting, Option>)`
(74–77, copies the map), public copy ctor `(UserStyle)` (65), public
`(UserStyleData, UserStyleSchema)` (~745 onward — *"Unrecognized style settings will be ignored.
Unlisted style settings will be initialized with that setting's default option"*), and an internal
`(ByteArray, UserStyleSchema)`. Conversions: `toWireFormat()` (132), `toUserStyleData()` (135),
`toMutableUserStyle()` (138); `MutableUserStyle.toUserStyle()` (338).

`MutableUserStyle.set(setting, option)` — 276–284:

```kotlin
public operator fun set(setting: UserStyleSetting, option: UserStyleSetting.Option) {
    require(selectedOptions.containsKey(setting)) { "Unknown setting $setting" }
    require(option.getUserStyleSettingClass() == setting::class.java) { … }
    selectedOptions[setting] = option
}
```

There is also a `set(settingId: UserStyleSetting.Id, option)` overload (297) that resolves the
setting by id first.

> ⚠ **KDoc contradicts the implementation.** `set`'s KDoc (267–275) says the option *"Must be a
> valid option for [setting]"* and declares `@throws IllegalArgumentException … if [option] is
> invalid for [setting]`. The body performs **no membership check** — only "setting is present" and
> "option class matches the setting class". A runtime-built option therefore passes. Same class of
> doc/code mismatch as `ComplicationDrawable.highlightDuration` above; trust the body.

`UserStyleSchema(userStyleSettings: List<UserStyleSetting>)` is a plain public constructor (428).
Useful members: `getDefaultUserStyle()` (617) — every setting mapped to its default option, which is
what `CurrentUserStyleRepository`'s backing `MutableStateFlow` starts from (710) — and
`findComplicationSlotsOptionForUserStyle(userStyle)` (693–699).

### Correction — options do *not* have to be enumerated in the schema

> **Supersedes an earlier entry in this file.** Both the old and new readings are of the **same**
> version (watchface-style 1.2.1), so this is a correction of a wrong reading, not a version
> difference. The superseded claim is quoted below rather than deleted, per this file's policy.

**An earlier entry in this file claimed** that only geometries enumerated in the `UserStyleSchema`
up front can ever be selected, i.e. that this mechanism can only express "switch between N
predefined layouts". **That is wrong**, checked against the same versions (watchface-style 1.2.1):

`CurrentUserStyleRepository.updateUserStyle(newUserStyle)` (718–722) calls `validateUserStyle`
(733–748), and that function `require`s only two things per entry:

1. the **setting** is `==` one in `schema.userStyleSettings` (736–741), and
2. the option's class matches the setting's class, via `value.getUserStyleSettingClass()` (742–747).

There is **no check that the option is a member of the setting's own option list.** A
`ComplicationSlotsOption` constructed at runtime with arbitrary `ComplicationSlotBounds` therefore
passes validation, as long as a `ComplicationSlotsUserStyleSetting` exists in the schema at all.
What must be enumerated up front is only the set of options a *system editor* can offer the user.

**Caveat on reachability:** `updateUserStyle` is `@RestrictTo(RestrictTo.Scope.LIBRARY_GROUP)`
(717). `@RestrictTo` is enforced by lint, not by the compiler or the JVM, so the call compiles and
runs — but it is not public API and lint will flag it (`RestrictedApi`).
`updateUserStyleForScreenshot` (725–731) is similarly restricted and returns an `AutoCloseable`
that restores the previous style via `compareAndSet`.

Also note the round-trip behaviour of a synthetic option: `UserStyle.toWireFormat` serialises
option **ids**, and the `UserStyle(UserStyleData, UserStyleSchema)` constructor documents that
*"Unrecognized style settings will be ignored. Unlisted style settings will be initialized with
that setting's default option"* (`CurrentUserStyleRepository.kt:745-752`). An id that isn't in the
schema therefore does not survive a restart — it falls back to the setting's default.

---

## `EditorSession` (watchface-editor 1.2.1, `androidx/wear/watchface/editor/EditorSession.kt`)

The whole artifact is two files — `EditorSession.kt` and `WatchFaceEditorContract.kt` — so the
surface below is exhaustive for this version.

### There is no programmatic way to assign a complication data source

Complete public surface of `interface EditorSession : AutoCloseable` (105):

| Member | Line | Mutability |
|---|---|---|
| `watchFaceComponentName: ComponentName` | 107 | read-only |
| `watchFaceId: WatchFaceId` | 113 | read-only |
| `userStyle: MutableStateFlow<UserStyle>` | 122 | **writable** |
| `previewReferenceInstant: Instant` | 125 | read-only |
| `userStyleSchema: UserStyleSchema` | 128 | read-only |
| `complicationSlotsState: StateFlow<Map<Int, ComplicationSlotState>>` | 137 | read-only |
| `commitChangesOnClose: Boolean` | 155 | writable |
| `complicationsPreviewData: StateFlow<Map<Int, ComplicationData>>` | 171 | read-only |
| `complicationsDataSourceInfo: StateFlow<Map<Int, ComplicationDataSourceInfo?>>` | 185 | read-only |
| `backgroundComplicationSlotId: Int?` | 188 | read-only |
| `getComplicationSlotIdAt(x, y): Int?` | 197 | query |
| `renderWatchFaceToBitmap(renderParameters, instant, slotIdToComplicationData): Bitmap` | 209 | query |
| `openComplicationDataSourceChooser(complicationSlotId): ChosenComplicationDataSource?` | 228 | **the only mutation path** |

**The contrast is deliberate and is the load-bearing fact:** `userStyle` is exposed as a
`MutableStateFlow` an app can write, while `complicationsDataSourceInfo`, `complicationSlotsState`
and `complicationsPreviewData` are all exposed as plain read-only `StateFlow` on the interface (the
impl's backing fields are `MutableStateFlow` at 463, 466 and 483, but that is not visible through
the interface). Style is app-writable by design; **which data source occupies a slot is not**.

`openComplicationDataSourceChooser` (215–230) is `@UiThread suspend`, opens the system chooser UI,
and returns `null` *"if the operation was cancelled"*, otherwise a `ChosenComplicationDataSource`
(404–408: `complicationSlotId`, `complicationDataSourceInfo`, `extras`). It throws
`IllegalStateException` if a previous invocation is still running. It is therefore **user-mediated
by construction** — there is no non-interactive variant, no "set" overload, and no writable flow
anywhere in the artifact.

Session construction: `createOnWatchEditorSession(activity: ComponentActivity)` (254) — must be
called on an Activity/Fragment initialisation path because it registers an activity result handler,
and is lifecycle-aware (auto-closes on `onDestroy`); `createHeadlessEditorSession(...)` (360);
`EDITING_SESSION_TIMEOUT = Duration.ofSeconds(4)` (390), thrown as
`TimeoutCancellationException`. `DEFAULT_PREVIEW_INSTANT = Instant.ofEpochMilli(-1L)` (236).

`WatchFaceEditorContract.kt`: `EditorRequest` (100) carries `watchFaceComponentName`,
`editorPackageName`, `initialUserStyle: UserStyleData?`, `watchFaceId`, `headlessDeviceConfig`,
`previewScreenshotParams` — again style only, no complication assignment; and
`PreviewScreenshotParams` (58).

> **Conclusion, checked exhaustively for these versions:** no API in standard AndroidX
> (`watchface`, `watchface-complications*`, `watchface-editor`) lets an app assign or reassign a
> complication slot's data source without the user picking it in the system chooser. The three
> plausible-looking candidates are all ruled out: `ComplicationSlot.defaultDataSourcePolicy` has an
> `internal` setter and is absent from `ComplicationSlotOverlay`;
> `WatchFaceHostApi.setDefaultComplicationDataSourceWithFallbacks` is called from
> `onComplicationsUpdated` but carries the library's own comment `// Note this is a NOP in the
> androidx flow.`; and `ComplicationDataSourceUpdateRequester` only asks an already-bound provider
> to refresh its data. `DefaultComplicationDataSourcePolicy` is a creation-time snapshot, surfaced
> to the system via `ComplicationSlotsManager.getDefaultProviderPolicies()` (:576).

## Engine lifecycle — when slots and schema are built (watchface 1.2.1, `WatchFaceService.kt`)

Searched for every call site, because "can the app make its slots be rebuilt?" comes up whenever
something is fixed at creation time.

- `createComplicationSlotsManager` (declared 509) and `createUserStyleSchema` (declared 487) are
  invoked only through their `…Internal` wrappers (520/523 and 492/494).
- Those wrappers are called from: `createWatchFaceInternal` (2173, the real construction path —
  schema at 2195–2199, then slot manager at 2202–2207), the metadata/headless query helpers at
  1951, 1974 and 1987, `createHeadlessInstance` (2100) and `createInteractiveInstance` (2153).
- `createWatchFaceInternal` itself is reached only from `maybeCreateWatchFace` (1160),
  `createHeadlessInstance` (2100) and `createInteractiveInstance` (2153) — all driven by the system
  over IPC, and 1145–1152 explicitly guards with `!engineWrapper.watchFaceCreatedOrPending()`.
- `onCreateEngine()` is `final override` (638): a `WatchFaceService` subclass cannot even
  participate in engine creation.

**Conclusion: nothing in the public API lets an app force its own engine to be destroyed and
recreated.** Every entry point is system-initiated. Anything fixed at
`createComplicationSlotsManager` time stays fixed until the system independently recreates the
engine (watch face reselected, reboot, process death, editor session).

`ComplicationSlotsManager.onComplicationsUpdated()` is called by the library at
`WatchFaceService.kt:1679`, once per batch, every time complication data arrives from the system
(`listenForComplicationChanges`, 1665–1680). So dirty flags set on a slot are consumed and pushed
to the system on the next data update without anyone calling it explicitly.

## Compiled surface of `internal` members (watchface 1.2.1 `classes.jar`, via `javap`)

Kotlin `internal` members compile to **JVM-`public` methods with a `$<module>` name suffix**, so
they are reachable by reflection *without* `setAccessible` and without tripping hidden-API
restrictions. Recorded because it changes what is technically possible, not because it is advisable
— the suffix encodes the library's Gradle module name and can change between releases.

`androidx.wear.watchface.ComplicationSlot`:

```
public final androidx.wear.watchface.complications.ComplicationSlotBounds getComplicationSlotBounds();
public final void setComplicationSlotBounds$watchface_release(ComplicationSlotBounds);
public final boolean isEnabled();
public final void setEnabled$watchface_release(boolean);
public final void setComplicationBoundsDirty$watchface_release(boolean);
public final void setEnabledDirty$watchface_release(boolean);
public final android.graphics.Rect computeBounds(android.graphics.Rect, boolean);
```

`androidx.wear.watchface.ComplicationSlotsManager`: `onComplicationsUpdated$watchface_release()`,
`applyComplicationSlotsStyleCategoryOption$watchface_release(ComplicationSlotsOption)`,
`init$watchface_release(...)`, `onComplicationSlotSingleTapped$watchface_release(int)`,
plus `setWatchFaceHostApi$watchface_release` / `setRenderer$watchface_release`.

Note `computeBounds` is JVM-public with no suffix (it is `public` + `@RestrictTo(LIBRARY_GROUP)`,
`ComplicationSlot.kt:1294-1295`), so it is callable directly, subject only to lint.

## `watchface-client` (watchface-client 1.2.1) — not usable by an ordinary app

`WatchFaceControlClient` (`androidx/wear/watchface/client/WatchFaceControlClient.kt:75`,
`createWatchFaceControlClient`) and `InteractiveWatchFaceClient` look like a way to drive a running
watch face from outside, including `updateWatchFaceInstance(newInstanceId, userStyle)`
(`InteractiveWatchFaceClient.kt:218`, and a `UserStyleData` overload at 226).

It is gated by permission: the AAR manifest declares

```xml
<service android:name="androidx.wear.watchface.control.WatchFaceControlService"
    android:exported="true"
    android:permission="com.google.android.wearable.permission.BIND_WATCH_FACE_CONTROL" />
```

(`watchface-1.2.1.aar`, `AndroidManifest.xml:43-47`). Binding requires that Google-namespace
permission, so this surface is for the system's own picker/editor processes. *Not verified on
device* — worth a `dumpsys package` protection-level check before ruling it out completely, since a
comparable Samsung permission turned out to be `normal`.

Useful semantics recorded from its KDoc anyway (221–226): `updateWatchFaceInstance` *"Sets the
current UserStyle … and clears any complication data. Setting the new UserStyle may have a side
effect of enabling or disabling complicationSlots"* — independent confirmation that user style is
the sanctioned lever for slot enable/disable.

## Other reusable facts

- `ComplicationData.tapAction: PendingIntent?` is public — `watchface-complications-data`
  1.3.0, `androidx/wear/watchface/complications/data/Data.kt:151`. This is what
  `onComplicationSlotSingleTapped` sends, so a watch face can dispatch a complication's own tap
  action itself if it needs to.
- `ComplicationHelperActivity.createComplicationDataSourceChooserHelperIntent` — its Javadoc states
  that from Android R onwards *"this API can only be called during an editing session"*. An
  app-initiated launch with no system-side editing session is cancelled by Wear Services.
  ⚠ **Reference unverified.** The quote is verbatim from a source read, but the class is **not** in
  `watchface-complications-data-source` 1.3.0 nor in `androidx.wear:wear` 1.3.0/1.4.0 — it is the
  legacy `android.support.wearable.complications` class, whose sources are not in this project's
  Gradle cache. Re-establish the `file:line` when a copy is available before relying on it.
- `WatchFaceService` public surface is small and contains **no way to force engine recreation**:
  `getXmlWatchFaceResourceId` (449), `getUiThreadHandler` (646), `getBackgroundThreadHandler`
  (684), `getSystemTimeProvider` (699), `getWallpaperSurfaceHolderOverride` (779). Everything that
  drives the engine lifecycle is `internal` (`WatchFace.kt`/`WatchFaceService.kt`).
- `ComplicationSlotBoundsType` values are `ROUND_RECT`, `BACKGROUND`, `EDGE`
  (`ComplicationSlot.kt:231-239`); the `@IntDef` annotation itself is `@RestrictTo(LIBRARY_GROUP)`
  while `ComplicationSlot.boundsType` is public.
- `ComplicationType` — **12** values, declared in `Type.kt` (not `ComplicationType.kt`),
  watchface-complications-data 1.3.0, lines 31–45, each wrapping a `WireComplicationData.TYPE_*`
  constant: `NO_DATA` (32), `EMPTY` (33), `NOT_CONFIGURED` (34), `SHORT_TEXT` (35), `LONG_TEXT`
  (36), `RANGED_VALUE` (37), `MONOCHROMATIC_IMAGE` (38, wire type `TYPE_ICON`), `SMALL_IMAGE` (39),
  `PHOTO_IMAGE` (40, wire type `TYPE_LARGE_IMAGE`), `NO_PERMISSION` (41), `GOAL_PROGRESS` (43) and
  `WEIGHTED_ELEMENTS` (45). The last two are `@RequiresApi(Build.VERSION_CODES.TIRAMISU)` (42, 44).
  Note the enum name does not always match the wire name.

---

*Draft — pending review. Contents are observations from published library sources at the versions
listed above; verify against the sources for the version you are building against before relying
on any specific line reference.*
