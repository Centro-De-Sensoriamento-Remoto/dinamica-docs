---
title: "Working with Subregions Using Region Manager"
nav_order: 2
parent: "Modeling Guides"
---
{% raw %}
# Working with Subregions Using Region Manager

## Overview

Region Manager exists for three distinct reasons, and it's worth being clear about which one applies before reaching for it:

- **The computation itself requires region-specific inputs.** [Patcher](functors/Patcher.html) and [Expander](functors/Expander.html) each take exactly one [Change Matrix](types/Change-Matrix-Type.html) and one [Transition Function Parameter Matrix](types/Transition-Function-Parameter-Matrix-Type.html) per call. If those change quantities or patch parameters genuinely differ by region, there's no single call that can express that — running once per region, with region-specific parameters, is the only way to get that behavior.
- **The map is too large to process as one raster.** Splitting into regions keeps each piece a manageable size to work with, independent of whether the calculation itself cares about regions at all.
- **A windowed or accumulating calculation would be distorted at a hard-clipped edge.** Anything that looks beyond the current cell — a cost surface, a distance calculation, a neighborhood statistic — needs \*real\* context past a region's boundary, not just reserved space for it. `borderCells` reserves that extra space around each region, but by default it's filled with null, not real data — getting real values into it also requires `keepNonRegionCells: Yes` on the [Regionalize Map](functors/Regionalize-Map.html) / [Regionalize Categorical Map](functors/Regionalize-Categorical-Map.html) call that produces the regional map.

The first case is structural: some functors simply can't vary their parameters by region any other way. The second and third are about how a computation is carried out, not what it computes — the same result could, in principle, come from one call over the whole map, if size or edge effects weren't a concern.

Whichever reason applies, the mechanics are the same: define the regions once, from a categorical map whose class values are the boundaries, and everything downstream — reading metadata, narrowing to one region, splitting a map into pieces, and merging the pieces back — works against that single definition. The running example through this page is the first case: running [Patcher](functors/Patcher.html) with a different change matrix and transition function parameter matrix per region.

## Defining regions

[Region Manager](functors/Region-Manager.html) is the container everything else on this page depends on.

| Port | Direction | Type | Required? | Description |
| --- | --- | --- | --- | --- |
| `regions` | Input | Categorical Map | Yes | Map of subregions, e.g., countries, states, counties, etc. |
| `borderCells` | Input | Non Negative Integer Value | No, default 0 | Number of lines and columns used to create an additional border around each region. |
| `regionManager` | Internal Output | Region Manager | — | The region manager, exposed to functors nested inside the container. |

A nonzero `borderCells` matters here too: [Patcher](functors/Patcher.html)'s own neighborhood search window (3×3 cells by default) means a region's edge cells still need real context beyond the hard-clipped boundary. `borderCells` alone only reserves that space, though — making it real data instead of null also requires `keepNonRegionCells: Yes` when the region is split out, covered in [Splitting a global map into regions](#splitting-a-global-map-into-regions) below.

**Example** — the shell everything else in this page builds on:

```
landscapeMap := LoadCategoricalMap "c:/data/landscape.tif" .none .default 0;
probabilitiesMap := LoadMap "c:/data/probabilities.tif";
regionsMap := LoadCategoricalMap "c:/data/regions.tif" .none .default 0;

// The sections below add their functors to this block, one section at a time.
RegionManager regionsMap 5 {{ }};
```

## Reading region metadata

[Get All Regions Info](functors/Get-All-Regions-Info.html) returns boundary details for every region at once, as a table:

| Port | Direction | Type | Required? | Description |
| --- | --- | --- | --- | --- |
| `regionManager` | Input | Region Manager | No, auto-bound | The region manager to read from. |
| `regionsInfo` | Output | Table | — | One row per region: `RegionId*`, `RegionLines`, `RegionColumns`, `RegionTopYCoordinate`, `RegionLeftXCoordinate`, `RegionBottomYCoordinate`, `RegionRightXCoordinate`. |

[Get Region Info](functors/Get-Region-Info.html) is the single-region equivalent, useful when you need more than a bounding box for one particular region — it also returns a mask isolating that region and its coordinate reference system:

| Port | Direction | Type | Required? | Description |
| --- | --- | --- | --- | --- |
| `regionId` | Input | Integer Value | No, auto-bound | Which region to describe. |
| `regionManager` | Input | Region Manager | No, auto-bound | The region manager to read from. |
| `regionMask` | Output | Categorical Map | — | A map isolating just this region. |
| `regionLines` | Output | Positive Integer Value | — | The region's height, in cells. |
| `regionColumns` | Output | Positive Integer Value | — | The region's width, in cells. |
| `regionProjection` | Output | Projection | — | The coordinate reference system of the source map. |
| `regionTopYCoordinate`, `regionLeftXCoordinate`, `regionBottomYCoordinate`, `regionRightXCoordinate` | Output | Real Value | — | The region's four coordinate boundaries. |

Both are for reading region metadata itself — bounding boxes, a region's mask, its coordinate system:

```
RegionManager regionsMap 5 {{
    allRegions := GetAllRegionsInfo;
}};
```

## Visiting one region, or every region

[Region](functors/Region.html) narrows scope to a single region for whatever's nested inside it:

| Port | Direction | Type | Required? | Description |
| --- | --- | --- | --- | --- |
| `regionId` | Input | Integer Value | No, auto-bound (editable) | Which region to select. |
| `regionManager` | Input | Region Manager | No, auto-bound | The region manager to select from. |
| `regionId` | Internal Output | Integer Value | — | Re-exposed to functors nested inside. |
| `regionManager` | Internal Output | Region Manager | — | Re-exposed to functors nested inside. |

A region's ID is one of the regions map's own category values, so the cheapest way to visit every region is [For Each Category](functors/For-Each-Category.html) against that categorization directly — no table needs to be built and then queried for its keys first, the way looping over [Get All Regions Info](functors/Get-All-Regions-Info.html)'s output would require. [For Each Category](functors/For-Each-Category.html) takes a Categorization, but since [Categorical Map Type](types/Categorical-Map-Type.html) converts to [Categorization Type](types/Categorization-Type.html) automatically on any connection, the regions map itself can be passed straight in — there's no need for an explicit extraction step like [Get Map Categories](functors/Get-Map-Categories.html) first.

As with [For Each](functors/For-Each.html), [For Each Category](functors/For-Each-Category.html)'s current-step output isn't named `regionId`, so [Region](functors/Region.html) is still nested inside to re-expose it under the right name — [Regionalize Map](functors/Regionalize-Map.html) and the rest of this page's functors auto-bind to a port by that exact name. The current step is read with [Step](functors/Step.html), whose `step` input auto-binds to the innermost loop: `regionId := Step;` gives it a name. Unlike an alias of the loop's internal output, such as `regionId = step;`, this name is kept when the script is saved in the graphical interface, so the script stays easy to edit.

[For Each Region](functors/For-Each-Region.html) bundles "define regions" and "loop over them" into one container, but it has its own required `regions` input and creates its own region manager internally, rather than sharing one from an enclosing [Region Manager](functors/Region-Manager.html). That works fine when the loop is the entire task. It doesn't work here, because this page's example needs the \*same\* region manager instance still available after the loop, for the merge — and [For Each Region](functors/For-Each-Region.html) can't provide that, since its manager stops existing once its own block ends.

```
RegionManager regionsMap 5 {{
    _ := ForEachCategory regionsMap {{
        regionId := Step;

        // regionManager auto-binds from the enclosing RegionManager.
        Region regionId {{ }};
    }};
}};
```

## Splitting a global map into regions

[Regionalize Map](functors/Regionalize-Map.html) and [Regionalize Categorical Map](functors/Regionalize-Categorical-Map.html) cut a global map down to one region's extent:

| Port | Direction | Type | Required? | Description |
| --- | --- | --- | --- | --- |
| `globalMap` | Input | Map / Categorical Map | Yes | The map to split. |
| `regionId` | Input | Integer Value | No, auto-bound | Which region to extract. |
| `keepNonRegionCells` | Input | Boolean | No, default No | If true, cells outside the region mask (including border cells) are kept rather than set to null. |
| `recreateCategories` | Input | Boolean | No, default No — [Regionalize Categorical Map](functors/Regionalize-Categorical-Map.html) only | If true, the region's category set is recomputed from the values actually present in it. If false, the full category set from the global map is kept, even categories absent from this particular region. |
| `regionManager` | Input | Region Manager | No, auto-bound | The region manager defining the split. |
| `regionalMap` | Output | Map / Categorical Map | — | The map cut down to this region. |

[Patcher](functors/Patcher.html) needs both the landscape and the spatial probability map at matching, region-sized extents. Its neighborhood search window means the border cells reserved by `borderCells` need to hold real data, not null — so `keepNonRegionCells` is set explicitly to `Yes` on both calls, rather than left at its default:

```
Region regionId {{
    regionalLandscape := RegionalizeCategoricalMap { globalMap = landscapeMap, keepNonRegionCells = .yes };
    regionalProbabilities := RegionalizeMap { globalMap = probabilitiesMap, keepNonRegionCells = .yes };
}};
```

## Selecting each region's parameters

[Patcher](functors/Patcher.html)'s `changes` and `transitionParameters` inputs are exactly what makes this a case where regions are structurally necessary — each is a single value per call, with no way to vary it by region except by calling [Patcher](functors/Patcher.html) once per region. Storing each region's parameters as rows in a table, keyed by `RegionId`, and slicing out the current region's rows with [Get Table From Key](functors/Get-Table-From-Key.html) keeps that variation in one place instead of duplicating the whole model per region.

| Port | Direction | Type | Required? | Description |
| --- | --- | --- | --- | --- |
| `table` | Input | Table | Yes | The table to read from. |
| `keys` | Input | Tuple | Yes | The leading key(s) identifying which sub-table to retrieve. |
| `result` | Output | Table | — | The matching sub-table, with those keys stripped off. |

```
changesByRegion := LoadTable "c:/data/changes_by_region.csv";
paramsByRegion := LoadTable "c:/data/params_by_region.csv";

regionChanges := GetTableFromKey changesByRegion regionId;
regionParams := GetTableFromKey paramsByRegion regionId;
```

`changesByRegion` is shaped `RegionId*`, `From*`, `To*`, `Cells`; `paramsByRegion` is shaped `RegionId*`, `From*`, `To*`, `Mean_Patch_Size`, `Patch_Size_Variance`, `Patch_Isometry`. Stripping `RegionId` leaves exactly the column layout [Change Matrix Type](types/Change-Matrix-Type.html) and [Transition Function Parameter Matrix Type](types/Transition-Function-Parameter-Matrix-Type.html) expect, so both convert automatically once connected to [Patcher](functors/Patcher.html) — no explicit conversion step needed.

## Collecting regional results

[Regional Map](functors/Regional-Map.html) and [Regional Categorical Map](functors/Regional-Categorical-Map.html) tag a per-region fragment under a shared name as it's produced — neither has an output; they're pure collectors, accumulating fragments as a side effect of the loop running:

| Port | Direction | Type | Required? | Description |
| --- | --- | --- | --- | --- |
| `globalMapName` | Input | Name | Yes | The shared name this regional fragment will be collected under. |
| `regionalMap` | Input | Map ([Regional Map](functors/Regional-Map.html)) / Categorical Map ([Regional Categorical Map](functors/Regional-Categorical-Map.html)) | Yes | The result to store — any map, at any extent, not necessarily already clipped to the region. It's clipped down to the corresponding region automatically. |
| `regionId` | Input | Integer Value | No, auto-bound | Which region this fragment belongs to. |
| `regionManager` | Input | Region Manager | No, auto-bound | The region manager this fragment belongs to. |

That last point is worth being explicit about: the map passed in doesn't have to already be region-sized — even the full global map would work, since [Regional Map](functors/Regional-Map.html)/[Regional Categorical Map](functors/Regional-Categorical-Map.html) clip it to the region internally rather than assuming it's already been through [Regionalize Map](functors/Regionalize-Map.html)/[Regionalize Categorical Map](functors/Regionalize-Categorical-Map.html). The worked example below still runs its map through [Regionalize Map](functors/Regionalize-Map.html)/[Regionalize Categorical Map](functors/Regionalize-Categorical-Map.html) first, but for a different reason: [Patcher](functors/Patcher.html) itself needs region-sized inputs to compute against, not just to store the result — the clipping done here is redundant on an already region-sized map, not required by [Regional Map](functors/Regional-Map.html) itself.

```
regionChanges := GetTableFromKey changesByRegion regionId;
regionParams := GetTableFromKey paramsByRegion regionId;

Region regionId {{
    regionalLandscape := RegionalizeCategoricalMap { globalMap = landscapeMap, keepNonRegionCells = .yes };
    regionalProbabilities := RegionalizeMap { globalMap = probabilitiesMap, keepNonRegionCells = .yes };

    { regionalChanged = changedLandscape, _ = corrodedProbabilities, _ = remainingChanges } :=
        Patcher regionalLandscape regionalProbabilities regionChanges regionParams;

    RegionalCategoricalMap "changed_landscape" regionalChanged;
}};
```

[Patcher](functors/Patcher.html) returns three outputs, and this example only stores one of them. `corrodedProbabilities` — the probability surface with used-up areas depleted — and `remainingChanges` — a Change Matrix of whatever couldn't be placed, given the current `neighborWindowLines`/`neighborWindowColumns`/`pruneFactor` — are both genuinely useful diagnostics in a real model, not values to ignore on principle. They're discarded here only because this page is illustrating region-manager mechanics rather than full Patcher diagnostics. Binding a discarded output to `_` isn't required — an unwanted output can simply be left out of the block entirely — but naming `corrodedProbabilities` and `remainingChanges` explicitly here signals that they were considered and deliberately skipped, not overlooked.

A model that does care about `remainingChanges` would most likely want it accumulated across regions too, the same way [the area-by-region example](#computing-per-class-areas-within-each-region) accumulates its table with [Mux Table](functors/Mux-Table.html) — checking, once the loop finishes, whether any region failed to place all of its requested changes.

## Merging regions back into one map

[Merge Regional Maps](functors/Merge-Regional-Maps.html) and [Merge Regional Categorical Maps](functors/Merge-Regional-Categorical-Maps.html) reassemble everything stored under a shared name back into one global mosaic:

| Port | Direction | Type | Required? | Description |
| --- | --- | --- | --- | --- |
| `globalMapName` | Input | Name | Yes | The name the fragments were collected under, via [Regional Map](functors/Regional-Map.html) or [Regional Categorical Map](functors/Regional-Categorical-Map.html). |
| `mergeNonRegionCells` | Input | Boolean | No, default No | If true, cells outside the region mask (including border cells) are merged in too, rather than ignored. Two overlapping cells can only be combined if they share the same value or one of them is null. |
| `regionManager` | Input | Region Manager | No, auto-bound | The region manager the fragments belong to. |
| `globalMap` | Output | Map / Categorical Map | — | The reassembled mosaic. |

There's a trap here worth naming: neither merge functor has a `sequenceInput` of its own, and nothing about `globalMapName` — just a literal string — creates a data dependency on the loop that populated it. Left as-is, the engine has no reason to run the merge \*after\* the loop rather than before or during it. [For Each Category](functors/For-Each-Category.html) does expose a `sequenceOutput` once the whole loop finishes, but with nowhere on the merge functor to plug it into, the fix is a [Group](functors/Group.html) wrapped around the merge, whose own `sequenceInput` the loop's `sequenceOutput` connects into.

A few more things worth knowing before relying on the merge:

- **Splitting keeps border cells so Patcher's neighborhood window has real context; merging discards them anyway.** Each region's own border zone duplicates territory another region already owns and computes for itself. Merging with `mergeNonRegionCells: Yes` would pull that duplicated, independently-computed data back in instead of leaving each region's own interior result as the authority for its own cells — which is why the worked example uses `keepNonRegionCells: Yes` when splitting, but leaves `mergeNonRegionCells` at its default `No`.
- **The merged map's format is inherited from the first fragment stored, not negotiated across all of them.** Cell type, null value, and categorization all come from whichever [Regional Map](functors/Regional-Map.html) or [Regional Categorical Map](functors/Regional-Categorical-Map.html) call registered first for that name — only the dimensions come from the regions map itself. If regions are processed in an order that isn't guaranteed, don't rely on which fragment "wins."
- **Mismatched null values fail the merge, not silently overwrite each other.** When `mergeNonRegionCells` brings overlapping border cells from two different regions together, they can only combine if they agree, or one of them is null — two regions disagreeing on what a cell's value should be raises an error rather than picking one.
- **A layer's sparse storage survives the merge**, so long as every regional fragment for that layer used it too — the merged global layer comes out sparse rather than being densified. See [Map Type](types/Map-Type.html)'s Storage section for what sparse storage means.
- **Fragments are consumed, not just read.** Once the merge for a given `globalMapName` runs, the manager no longer holds those fragments — there's no merging the same name twice, and nothing left to read back under it afterward.

## Relaying a Region Manager between functors

[Region Manager Value](functors/Region-Manager-Value.html) exists purely to pass a Region Manager value through — the same relay role [Struct](types/Struct-Type.html)'s carrier functor plays for structs. Its own input auto-binds to the enclosing container's `regionManager` by default and cannot be given as a constant.

## Putting it together

```
landscapeMap := LoadCategoricalMap "c:/data/landscape.tif" .none .default 0;
probabilitiesMap := LoadMap "c:/data/probabilities.tif";
regionsMap := LoadCategoricalMap "c:/data/regions.tif" .none .default 0;

changesByRegion := LoadTable "c:/data/changes_by_region.csv";
paramsByRegion := LoadTable "c:/data/params_by_region.csv";

RegionManager regionsMap 5 {{
    sequenceOut := ForEachCategory regionsMap {{
        regionId := Step;

        regionChanges := GetTableFromKey changesByRegion regionId;
        regionParams := GetTableFromKey paramsByRegion regionId;

        Region regionId {{
            regionalLandscape := RegionalizeCategoricalMap { globalMap = landscapeMap, keepNonRegionCells = .yes };
            regionalProbabilities := RegionalizeMap { globalMap = probabilitiesMap, keepNonRegionCells = .yes };

            { regionalChanged = changedLandscape, _ = corrodedProbabilities, _ = remainingChanges } :=
                Patcher regionalLandscape regionalProbabilities regionChanges regionParams;

            RegionalCategoricalMap "changed_landscape" regionalChanged;
        }};
    }};

    _ := Group sequenceOut {{
        finalLandscape := MergeRegionalCategoricalMaps "changed_landscape" .no;
        SaveCategoricalMap finalLandscape "c:/data/changed_landscape_merged.tif";
    }};
}};
```

One region manager, defined once at the top, is what threads the whole thing together: [For Each Category](functors/For-Each-Category.html) loops directly against the categories already attached to `regionsMap`, [Get Table From Key](functors/Get-Table-From-Key.html) slices each region's own change matrix and transition parameters out of the two shared tables, [Region](functors/Region.html) narrows against the manager once per loop iteration, [Regional Categorical Map](functors/Regional-Categorical-Map.html) stores fragments into it, and [Merge Regional Categorical Maps](functors/Merge-Regional-Categorical-Maps.html) — deliberately delayed until the loop's `sequenceOutput` fires — reads every one of those fragments back out of the same instance.

## Computing per-class areas within each region

[Calc Areas](functors/Calc-Areas.html) returns a table of every category's area within a map — this section computes one separately per region and accumulates them into a single table, one region's worth of rows at a time.

| Port | Direction | Type | Required? | Description |
| --- | --- | --- | --- | --- |
| `source` | Input | Categorical Map | Yes | The map to measure. |
| `useAuthalicArea` | Input | Boolean | No, default Yes | For geographic (Lat/Long) grids, whether to use an authalic sphere for more accurate area at all latitudes, rather than treating every cell as the same size. |
| `areas` | Output | Table | — | `Category*`, `Area_In_Cells`, `Area_In_Hectares`, `Area_In_Square_Meters`. |

Since each region produces its own `Category`-keyed table, and the goal is one combined table across every region, the accumulator needs a second, leading key — `RegionId` — so each region's rows land in their own, non-overlapping slice. [Mux Table](functors/Mux-Table.html) carries that combined table across loop iterations:

| Port | Direction | Type | Required? | Description |
| --- | --- | --- | --- | --- |
| `initial` | Input | Table | Yes | The starting value, before any iteration has run. |
| `feedback` | Input | Table | Yes | The value produced by the current iteration, becoming `table` for the next one. |
| `table` | Output | Table | — | The accumulated value entering the current iteration. |

This section doesn't use [Region](functors/Region.html) at all — `regionId` is used directly, since [Regionalize Categorical Map](functors/Regionalize-Categorical-Map.html) and [Set Table By Key](functors/Set-Table-By-Key.html) both auto-bind or accept it positionally without needing it re-exposed under a container of its own. There's also no windowed calculation here, so unlike the [Patcher](functors/Patcher.html) example, `keepNonRegionCells` is left at its default — [Calc Areas](functors/Calc-Areas.html) only tallies cells within the region itself:

```
landscapeMap := LoadCategoricalMap "c:/data/landscape.tif" .none .default 0;
regionsMap := LoadCategoricalMap "c:/data/regions.tif" .none .default 0;

emptyRegionAreas := Table [
    "RegionId*#real", "Category*#real", "Area_In_Cells#real", "Area_In_Hectares#real", "Area_In_Square_Meters#real"
];

RegionManager regionsMap 5 {{
    _ := ForEachCategory regionsMap {{
        regionId := Step;

        accumulatedAreas := MuxTable emptyRegionAreas nextAccumulatedAreas;

        regionalLandscape := RegionalizeCategoricalMap landscapeMap regionId;
        areaTable := CalcAreas regionalLandscape .no;

        // regionId (an Integer Value) converts to a one-element Tuple
        // automatically here, since it's a connected variable, not a literal.
        nextAccumulatedAreas := SetTableByKey accumulatedAreas regionId areaTable;
    }};

    // nextAccumulatedAreas, not accumulatedAreas (the mux's own output,
    // which lags one iteration behind), holds every region's rows once the
    // loop finishes. The Table carrier passes it out of the loop's scope,
    // since := always binds a functor call.
    allRegionAreas := Table nextAccumulatedAreas;
    SaveTable allRegionAreas "c:/data/area_by_region.csv";
}};
```

Unlike the map-merging example earlier on this page, no [Group](functors/Group.html)/`sequenceOutput` workaround is needed to order the save correctly — `nextAccumulatedAreas` is an ordinary data value with a real dependency chain running back through every iteration, so the engine already knows to wait.

This loop runs one region strictly after another, not in parallel. Each iteration's `accumulatedAreas` is fed directly by the previous iteration's `nextAccumulatedAreas`, so the next region can't start until the current one has finished and been folded into the running table — even though, taken alone, no region's area calculation actually depends on any other region's.

## Processing windows without a Region Manager

[Load Map](functors/Load-Map.html) and [Load Categorical Map](functors/Load-Categorical-Map.html) accept a crop window, given by two opposite corners in the map's projection units, and load only the cells inside it. [Crop Map To Extents](functors/Crop-Map-To-Extents.html) applies the same kind of window to a map that's already in the model. Looping over a table of windows gives region-like processing without a Region Manager: each iteration works on one rectangle of the map, and only that rectangle is read from the file. This covers the case where the map is too large to process as one raster.

Windows differ from regions in a few ways:

- **A window is a rectangle.** There's no region mask: every cell inside the rectangle belongs to the window. Cells shared by overlapping windows are processed once per window.
- **There's no `borderCells`.** To give a windowed calculation real context past the edge, enlarge the window by the number of cells needed times the cell size. Every corner must stay inside the map's extent, otherwise the load or the crop fails.
- **The window always holds whole cells.** A corner that falls inside a cell is moved outward to that cell's edge.
- **There's no merge functor.** Each window's result is saved to its own file or folded into a table, as in the examples below. Windows can still be joined with a calculator, at a high cost; see [Merging windows with Calculate Map](#merging-windows-with-calculate-map).

Use the window of [Load Map](functors/Load-Map.html) or [Load Categorical Map](functors/Load-Categorical-Map.html) when the map comes from a file: only the cells inside the window are read, also from URLs, archives and STACIT queries. Use [Crop Map To Extents](functors/Crop-Map-To-Extents.html) for a map produced inside the model, where there's no file to read from.

### Defining the windows

A table with one row per window, keyed by an id, holds the corners. The column names below are the ones [Get All Regions Info](functors/Get-All-Regions-Info.html) uses, so the same loop also works with windows taken from a regions map:

```
windows := Table [
    "RegionId*", "RegionTopYCoordinate", "RegionLeftXCoordinate", "RegionBottomYCoordinate", "RegionRightXCoordinate",
    1, 8369000, 586000, 8357000, 601000,
    2, 8369000, 601000, 8357000, 616000,
    3, 8357000, 586000, 8345000, 601000,
    4, 8357000, 601000, 8345000, 616000
];
```

[Get All Regions Info](functors/Get-All-Regions-Info.html) returns the bounding box of every region in this same shape, plus `RegionLines` and `RegionColumns`, which the loop doesn't read. The boxes are the outer edges of each region's cells and don't include `borderCells`. To use them, place the loop inside the same [Region Manager](functors/Region-Manager.html) block, after `regionsInfo`, and iterate over `regionsInfo` instead of `windows`:

```
regionsMap := LoadCategoricalMap "c:/data/regions.tif" .none .default 0;

RegionManager regionsMap {{
    regionsInfo := GetAllRegionsInfo;
}};
```

### Loading each window from a file

Each iteration reads the window's corners with [Get Table Value](functors/Get-Table-Value.html), loads only that window of the landscape, saves it as a separate file and adds its class areas to a table keyed by window id. The accumulation follows the same [Mux Table](functors/Mux-Table.html) pattern as [Computing per-class areas within each region](#computing-per-class-areas-within-each-region):

```
windows := Table [
    "RegionId*", "RegionTopYCoordinate", "RegionLeftXCoordinate", "RegionBottomYCoordinate", "RegionRightXCoordinate",
    1, 8369000, 586000, 8357000, 601000,
    2, 8369000, 601000, 8357000, 616000,
    3, 8357000, 586000, 8345000, 601000,
    4, 8357000, 601000, 8345000, 616000
];

windowIds := GetTableKeys windows;

emptyWindowAreas := Table [
    "RegionId*#real", "Category*#real", "Area_In_Cells#real", "Area_In_Hectares#real", "Area_In_Square_Meters#real"
];

_ := ForEach windowIds {{
    windowId := Step;

    topY := GetTableValue windows windowId "RegionTopYCoordinate";
    leftX := GetTableValue windows windowId "RegionLeftXCoordinate";
    bottomY := GetTableValue windows windowId "RegionBottomYCoordinate";
    rightX := GetTableValue windows windowId "RegionRightXCoordinate";

    // Only the cells inside the window are read from the file.
    windowLandscape := LoadCategoricalMap "c:/data/landscape.tif" .none .default 0 leftX topY rightX bottomY;

    // One file per window, numbered by the window id.
    SaveMap { map = windowLandscape, filename = "c:/data/landscape_window.tif", step = windowId };

    accumulatedAreas := MuxTable emptyWindowAreas nextAccumulatedAreas;
    windowAreas := CalcAreas windowLandscape;
    nextAccumulatedAreas := SetTableByKey accumulatedAreas windowId windowAreas;
}};

allWindowAreas := Table nextAccumulatedAreas;
SaveTable allWindowAreas "c:/data/area_by_window.csv";
```

The table values returned by [Get Table Value](functors/Get-Table-Value.html) hold Reals, so they convert to the window coordinate ports automatically. The four windows tile the map without overlapping, so the table counts every cell once.

### Cropping a map computed in the model

A map produced inside the model has no file to load a window from, so it's cropped with [Crop Map To Extents](functors/Crop-Map-To-Extents.html) instead. Here the distance to forest (class 2) is computed over the whole landscape, because the distance near a window's edge depends on forest outside the window, and only then split into windows. `windows` and `windowIds` are the same as in the previous example:

```
landscapeMap := LoadCategoricalMap "c:/data/landscape.tif" .none .default 0;
forestDistance := CalcDistanceMap landscapeMap [ 2 ];

_ := ForEach windowIds {{
    windowId := Step;

    topY := GetTableValue windows windowId "RegionTopYCoordinate";
    leftX := GetTableValue windows windowId "RegionLeftXCoordinate";
    bottomY := GetTableValue windows windowId "RegionBottomYCoordinate";
    rightX := GetTableValue windows windowId "RegionRightXCoordinate";

    windowDistance := CropMapToExtents forestDistance leftX topY rightX bottomY;
    SaveMap { map = windowDistance, filename = "c:/data/forest_distance_window.tif", step = windowId };
}};
```

### Merging windows with Calculate Map

There's no functor that merges windows, but [Calculate Map](functors/Calculate-Map.html) and [Calculate Categorical Map](functors/Calculate-Categorical-Map.html) can combine them. When the inputs have different extents, the calculator works on [virtual versions](Image-Virtualization.html) of them that share one extent: the bounding box covering all inputs. In each virtual map, cells outside the original map's extent are null, so an expression that takes the non-null input in each cell joins the windows into one map.

This merge is slow. The calculator scans every cell of the virtual extent, which is the whole box covering the inputs, even though each window fills only part of it. The *Raster map virtualization* option must also allow it: *Limited* reports an error when the virtual maps are very large compared to the inputs, and *Not Allowed* reports an error whenever virtualization is needed. See [Controlling Virtualization](Image-Virtualization.html#controlling-virtualization).

**Merging inside the loop.** [Mux Categorical Map](functors/Mux-Categorical-Map.html) carries the merged map across iterations, and each iteration adds the current window to it. Every iteration scans the box covering the windows merged so far, so merging N windows costs up to N scans of the whole map:

```
windows := Table [
    "RegionId*", "RegionTopYCoordinate", "RegionLeftXCoordinate", "RegionBottomYCoordinate", "RegionRightXCoordinate",
    1, 8369000, 586000, 8357000, 601000,
    2, 8369000, 601000, 8357000, 616000,
    3, 8357000, 586000, 8345000, 601000,
    4, 8357000, 601000, 8345000, 616000
];

windowIds := GetTableKeys windows;

// First window, the same as row 1 of windows.
firstLandscape := LoadCategoricalMap "c:/data/landscape.tif" .none .default 0 586000 8369000 601000 8357000;

// Initial map of Mux Categorical Map: the first window, classified as in the
// loop. Merging it again in the first iteration leaves it unchanged.
firstForest := ## [ if #firstLandscape == 2 then 1 else 0 ] .int8 .default .auto .none;

_ := ForEach windowIds {{
    windowId := Step;

    topY := GetTableValue windows windowId "RegionTopYCoordinate";
    leftX := GetTableValue windows windowId "RegionLeftXCoordinate";
    bottomY := GetTableValue windows windowId "RegionBottomYCoordinate";
    rightX := GetTableValue windows windowId "RegionRightXCoordinate";

    windowLandscape := LoadCategoricalMap "c:/data/landscape.tif" .none .default 0 leftX topY rightX bottomY;

    // Marks forest (class 2) with 1 and the other classes with 0.
    windowForest := ## [ if #windowLandscape == 2 then 1 else 0 ] .int8 .default .auto .none;
    SaveMap { map = windowForest, filename = "c:/data/forest_window.tif", step = windowId };

    mergedForest := MuxCategoricalMap firstForest nextMergedForest;

    // Outside the window, windowForest is null and the merged value is kept.
    nextMergedForest := ## [ if isNull(#windowForest) then #mergedForest else #windowForest ] .int8 .default .auto .none;
}};

allForest := CategoricalMap nextMergedForest;
SaveMap allForest "c:/data/forest_merged.tif";
```

**Merging after the loop.** Loading the saved windows and combining them in a single calculator scans the whole box only once. Each window is a separate input, though, so the expression is written for a fixed number of windows. The loop is the previous one without the merge. The loads read files the loop writes, which is not a data dependency, so a [Group](functors/Group.html) waits for the loop's `sequenceOutput`, as in [Merging regions back into one map](#merging-regions-back-into-one-map):

```
windowsSaved := ForEach windowIds {{
    windowId := Step;

    topY := GetTableValue windows windowId "RegionTopYCoordinate";
    leftX := GetTableValue windows windowId "RegionLeftXCoordinate";
    bottomY := GetTableValue windows windowId "RegionBottomYCoordinate";
    rightX := GetTableValue windows windowId "RegionRightXCoordinate";

    windowLandscape := LoadCategoricalMap "c:/data/landscape.tif" .none .default 0 leftX topY rightX bottomY;

    // Marks forest (class 2) with 1 and the other classes with 0.
    windowForest := ## [ if #windowLandscape == 2 then 1 else 0 ] .int8 .default .auto .none;
    SaveMap { map = windowForest, filename = "c:/data/forest_window.tif", step = windowId };
}};

_ := Group windowsSaved {{
    // Window 1, read with the same suffix SaveMap added to the file name.
    forest1 := LoadCategoricalMap { filename = "c:/data/forest_window.tif", suffixDigits = 2, step = 1 };
    forest2 := LoadCategoricalMap { filename = "c:/data/forest_window.tif", suffixDigits = 2, step = 2 };
    forest3 := LoadCategoricalMap { filename = "c:/data/forest_window.tif", suffixDigits = 2, step = 3 };
    forest4 := LoadCategoricalMap { filename = "c:/data/forest_window.tif", suffixDigits = 2, step = 4 };

    allForest := ## [
        if not isNull(#forest1) then #forest1
        else if not isNull(#forest2) then #forest2
        else if not isNull(#forest3) then #forest3
        else #forest4
    ] .int8 .default .auto .none;

    SaveMap allForest "c:/data/forest_merged.tif";
}};
```
{% endraw %}
