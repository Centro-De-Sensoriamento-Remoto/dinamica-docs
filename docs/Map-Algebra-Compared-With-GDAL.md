---
title: "Map Algebra Compared with GDAL"
nav_order: 8
parent: "Language and Expressions"
---
{% raw %}
# Map Algebra Compared with GDAL

> This page compares the map calculators of Dinamica EGO 8.15.0 with `gdal raster calc` from GDAL 3.12. The use of shapes in the map calculators is available in Dinamica EGO 9.0.0 and later.[^900] Both tools are under active development; check the release notes of each before relying on a specific detail. A companion page, [Map Algebra Compared with Python](Map-Algebra-Compared-With-Python.html), compares the same features with Python.

## Overview

`gdal raster calc` is the GDAL command for raster algebra. Like [Calculate Map](functors/Calculate-Map.html), it evaluates an expression once for each cell of an output raster, and its expression language, muparser, has operators and functions similar to Calculate Map's. Other GDAL commands, such as `gdal raster neighbors`, `gdal raster reclassify` and `gdal vector rasterize`, run as separate steps whose results can be passed to `gdal raster calc`.

The two tools differ in what the expression can see while it runs:

- **`gdal raster calc`** sees the value of each input band **at the current pixel**, the pixel's georeferenced coordinates and a few constants. Anything that needs other pixels, tables or random numbers must be computed by another command before or after the calculation.
- **Calculate Map** sees the current cell of each input map, but it can also read **any other cell**, aggregate **windows** of cells, query **lookup tables and multi-column tables**, use the features of a **shape**, draw **random numbers**, bind **local variables** and catch **algebraic errors**, all inside a single expression.

As a result, every calculation that `gdal raster calc` can express has a Calculate Map equivalent; the few features GDAL writes more concisely are listed in [What GDAL expresses more concisely](#what-gdal-expresses-more-concisely). The reverse is not true: neighbourhood, table, random-access and stochastic expressions have no equivalent inside a GDAL expression.

This page compares **expressive power**, meaning what a single expression can compute. It does not rank the two tools as products. GDAL is a data-processing library with a very broad set of formats and utilities, and Dinamica EGO reads and writes maps through GDAL.

## At a glance

| Capability | Dinamica EGO 8.15.0 (Calculate Map) | GDAL 3.12 (`gdal raster calc`) |
| --- | --- | --- |
| Evaluation | Per cell | Per pixel |
| Arithmetic, comparison and logical operators | Yes | Yes |
| Bitwise operators | No | No |
| Conditionals | `if ... then ... else` | `cond ? a : b` |
| Mathematical functions | Trigonometric, exp, logarithms, rounding, `clamp`, `clampMod`, `signal` | Trigonometric and hyperbolic, exp, logarithms, rounding, `sign` |
| Local variables | `let ... in` | No |
| Several results from one evaluation | Struct expression in [Calculate Multiple Maps](functors/Calculate-Multiple-Maps.html), with shared `let` variables | Several `--calc` expressions, each evaluated independently |
| Missing data | Abstract `null`, `isNull`, `null(#map)` | `NODATA` sentinel variable, NaN, `--propagate-nodata` |
| Error recovery | `EXPR ? FALLBACK` | No |
| Halt on an invalid state | `abort` | No |
| Multiband input | Layers are extracted and connected as separate maps | Native, with automatic band broadcasting |
| Grid position | `line`, `column` | No |
| Georeferenced position | Derived from map attributes | `_CENTER_X_`, `_CENTER_Y_` |
| Value at another cell | `#map[line, col]`, `#map[[line, col]]`, with mirroring | No |
| Neighbourhood statistics | `nbMin`, `nbMax`, `nbSum`, `nbProd`, `nbCount`, `nbAverage`, `nbMedian`, `nbMode`, `nbVar`, `nbStdDev`, null cells skipped | No (separate `gdal raster neighbors` step) |
| Arg-min / arg-max of a window | `nbMinRef`, `nbMaxRef` | No |
| Convolution | `nbConvol` with any rectangular kernel from a lookup table | No (separate `gdal raster neighbors` step, odd square kernels) |
| User-defined window aggregation | `nbReduce` | No |
| Lookup tables | Exact, bounds, closest key, linear interpolation, key-exists test | No (separate `gdal raster reclassify` step) |
| Multi-column tables | Multi-key join, named or indexed column | No |
| Vector features as input | [Shapes](#shapes), referred to as maps[^900] | No (separate `gdal vector rasterize` step) |
| Grid and projection of the vector features | Taken from the maps of the calculation, when it has maps; reprojected automatically[^900] | Copied from a map with `gdal raster create --like`, or given as options; reprojected in a separate step |
| Overlapping features | Last, sum, minimum or maximum[^900] | Last, or sum with `--add` |
| Calculation with vector features and no map | [Yes](#calculations-with-only-shapes), on the default grids of the shapes[^900] | Yes, after rasterizing them with a given resolution or size |
| Statistics by polygon | [Extract Categorical Map Attributes](#statistics-and-regions-defined-by-polygons), one class per cell[^900] | Separate `gdal raster zonal-stats` command, each polygon on its own, with optional fractional coverage |
| Random numbers | `rand`, `rUniform`, `rNormal`, `rPoisson` | No |
| Whole-map statistics in the same calculation | Through [Extract Map Attributes](functors/Extract-Map-Attributes.html) connected as a table | No |
| Global operations (connected components, distance maps, iterative solvers) | Other functors in the model | Other GDAL commands, as separate steps |
| Inputs with different extent or resolution | Reconciled automatically by [image virtualization](Image-Virtualization.html) | Different resolutions accepted; inputs should cover the same extent |
| Out-of-range results | The cell becomes null | Clamped to the range of the output data type by GDAL's standard conversion |
| Large rasters | Tiled automatically | Processed block by block |
| Native compilation | Automatic with the optional native expression support package | No |
| Parallel evaluation | Automatic, on all workers, and on accelerator devices when enabled | Not documented for the expression; compression and warping have their own thread options |

## Execution model

| Aspect | Dinamica EGO | GDAL |
| --- | --- | --- |
| Evaluation | The expression describes the value of one cell; the functor evaluates it for every cell of the result | The expression describes the value of one pixel; the command evaluates it for every pixel of the result |
| Binding inputs | Maps, tables and values bound to script variables, referred to as `#name`, `%name` and `$name` in the [abbreviated syntax](EGO-Script.html#calculator-functor-shorthand) | Each input is given a name (`-i A=file.tif`) and referred to as `A` or `A[band]` |
| Kinds of input | Maps, shapes[^900], lookup tables, multi-column tables and scalar values | Rasters only |
| Precision | Always real (double precision), converted to the Cell Type at the end | Always 64-bit floating point, converted to the output data type at the end |
| Alignment | Image virtualization builds a common extent at the highest resolution among the input maps; only their projection must match. Shapes are rasterized on that grid and reprojected when necessary[^900] | Inputs must share the CRS (unless `--no-check-crs`) and should cover the same extent; resolutions may differ |
| Output | One map per functor, or several maps from Calculate Multiple Maps | One dataset, with one band per expression |
| Out-of-range results | The cell becomes null | Clamped to the range of the output data type |

Both tools therefore agree on the basic model: one expression, evaluated per cell, in double precision, converted to the output type at the end. They differ in how inputs are bound and aligned, and in what the expression can reach.

### Inputs and outputs

In EGO Script, maps are read with [Load Map](functors/Load-Map.html) and written with [Save Map](functors/Save-Map.html). The arguments after the expression of a calculator are, in order, its Cell Type, Null Value, Result Sparsity and Result Format; see [Calculate Map](functors/Calculate-Map.html).

```
Script {{
    dem := LoadMap "dem.tif";

    scaled := # [ #dem / 1000 ] .float32 -9999 .auto .none;

    SaveMap scaled "scaled.tif";
}};
```

In `gdal raster calc`, the inputs are given with `-i`, the result with `-o`, and the Cell Type and Null Value correspond to `--ot` and `--nodata`:

```bash
gdal raster calc -i "D=dem.tif" --calc "D / 1000" --propagate-nodata --nodata -9999 --ot Float32 -o scaled.tif
```

`--propagate-nodata` makes the result NoData wherever an input is NoData, as null does in Dinamica EGO. Without it, the NoData value enters the expression as a number: a cell of -9999 would become -9.999.

## Feature by feature

Each section below shows a Calculate Map statement and what GDAL offers for the same calculation. The same statements are used on [Map Algebra Compared with Python](Map-Algebra-Compared-With-Python.html#feature-by-feature).

### Null values and errors

In Dinamica EGO, `null` is an abstract value that propagates through any arithmetic, `isNull` tests it, and `EXPR ? FALLBACK` replaces any algebraic error (division by zero, missing table key, null operand) with another expression. `abort` halts the model when the expression reaches an invalid state. See [Null Value Handling](Calculate-Functors.html#null-value-handling).

```
// Biomass per unit of area; 0 where either map is null or the area is zero
ratio := # [ (#biomass / #area) ? 0 ] .float32 .default .auto .none;
```

In GDAL, a NoData input either makes the whole output pixel NoData (`--propagate-nodata`) or enters the expression as its numeric sentinel, which the expression can compare against the `NODATA` variable. There is no error-recovery operator, so a division by zero must be prevented with a conditional before it happens:

```bash
gdal raster calc -i "B=biomass.tif" -i "A=area.tif" --calc "A == 0 ? 0 : B / A" --ot Float32 -o ratio.tif
```

The command above handles the zero area only; the NoData cells of either input still need their own comparisons in the expression.

### Local variables and several outputs

`let ... in` evaluates a sub-expression once per cell and names it. In Calculate Multiple Maps, the variables are shared by every output:

```
indices := #* [
    let _ndvi: (#nir - #red) / (#nir + #red) in
    { ndvi: _ndvi, vigorous: if _ndvi > 0.6 then 1 else 0 }
] .float32 .default .auto .none;
```

In GDAL, a repeated sub-expression must be written out again, and several `--calc` expressions do not share intermediate results:

```bash
gdal raster calc -i "N=nir.tif" -i "R=red.tif" \
  --calc "(N - R) / (N + R)" --calc "(N - R) / (N + R) > 0.6 ? 1 : 0" \
  --propagate-nodata --nodata -9999 --ot Float32 -o indices.tif
```

### Grid position and values at other cells

`line` and `column` give the 1-based position of the current cell. `#map[LINE, COL]` reads a map at a computed coordinate: coordinates outside the map are mirrored back into range, and a null target reads as 0. `#map[[LINE, COL]]` does the same but keeps the null. Because the coordinates are ordinary expressions, the cell read can depend on other maps or tables:

```
// Elevation at the cell pointed to by the row and column offsets of a flow direction
downstream := # [ #elevation[[line + #rowOffset, column + #columnOffset]] ] .float32 .default .auto .none;
```

A GDAL expression has no grid position and can only read the current pixel of each input.

### Neighbourhoods

The `nbN` functions aggregate a rectangular window, skipping null cells and mirroring the cells outside the map. Because they are ordinary expressions, they can be combined with conditionals, tables and other windows in the same calculation, and the window can be anchored anywhere, not just at the current cell:

```
// Local relief, only where the cell is forest (class 3) and the 5x5 window is mostly valid
relief := # [
    if #landuse == 3 and nbCount(#dem, 5, 5) >= 20
    then nbMax(#dem, 5, 5) - nbMin(#dem, 5, 5)
    else null
] .float32 .default .auto .none;
```

`nbMinRef` and `nbMaxRef` return the position of the window minimum or maximum, mapped to a lookup table or to a second map. `nbConvol` applies any rectangular kernel stored in a lookup table.

GDAL 3.12 computes fixed neighbourhood statistics with `gdal raster neighbors`, as a separate step that writes a new raster. That step applies one method (`sum`, `mean`, `min`, `max`, `stddev`, `median` or `mode`) to one square, odd-sized window centred on each pixel, with the weights given by `--kernel`: `equal` gives every cell the same weight, and custom square kernels are also accepted. The result can then be used as an input to `gdal raster calc`, but the window cannot depend on the expression, cannot be anchored elsewhere and cannot be evaluated only where a condition holds. The relief above needs a `max` and a `min` step, plus a validity mask computed with `gdal raster calc` and summed with `--method sum` to count the valid cells, before the final calculation. `gdal raster neighbors` also returns NoData wherever the centre pixel is NoData, while the Dinamica EGO window functions still aggregate the other cells of the window there, and it does not mirror the cells at the edges of the map.

### User-defined window aggregation

`nbReduce` folds a window into one value with an accumulator written in the expression itself. It covers every built-in neighbourhood operator except `nbMedian` and `nbMode`, and any other aggregation that can be computed with a running accumulator. It can also read other maps at each window element:

```
// Sum of the biomass over the cells of the 5x5 window that have the same class as the centre cell
classBiomass := # [
    nbReduce(#landuse, 0,
        if not isNull(_elem) and _elem == #landuse then _acc + #biomass[_eline, _ecolumn] else _acc,
        5, 5)
] .float32 .default .auto .none;
```

GDAL has no equivalent.

### Tables

Lookup tables give per-cell joins with exact, bound, closest-key and interpolated lookups. Multi-column tables join on several keys at once:

```
// Transition probability keyed by land-use class and elevation zone, weighted by a factor interpolated by slope
probability := # [
    %transitions[[#landuse, %zones[<= #elevation]]] * %slopeFactor[/ #slope]
] .float32 .default .auto .none;
```

GDAL can reclassify a raster with `gdal raster reclassify`, as a separate step that maps values or ranges of values to new values. It cannot query a table from inside an expression, key a lookup on a computed value, join on several keys or interpolate between keys.

### Random numbers

`rand`, `rUniform`, `rNormal` and `rPoisson` draw one sample per cell. This allows stochastic allocation and Monte Carlo perturbation in a single calculation:

```
allocated := ## [ if rand < %probabilityByClass[#landuse] then 1 else 0 ] .uint8 .default .auto .none;
```

GDAL expressions have no random functions.

### Shapes

A shape, the vector features loaded by [Load Shape](functors/Load-Shape.html) from any format supported by GDAL/OGR, is an operand of the expression like a map.[^900] Each feature gives its cells the value of an attribute or a constant, and the cells outside every feature are null. The shape is rasterized on demand, in blocks, on the grid defined by the maps of the calculation, and is reprojected when its projection is different:

```
@charset = UTF-8
Script {{
    biomass := LoadMap "biomass.tif";

    // The value of each cell is the factor of the municipality that covers its center.
    municipalityFactor := LoadShape { filename = "municipalities.gpkg", shapeAttributeName = $"(factor)" };

    // Biomass adjusted by the factor of each municipality; null outside the municipalities
    adjusted := # [ #biomass * #municipalityFactor ] .float32 -9999 .auto .none;

    SaveMap adjusted "adjusted.tif";
}};
```

Every image operator accepts a shape, including the neighbourhood functions: `nbCount(#protectedAreas, 5, 5)` counts the cells of the window inside a protected area. When the calculation has maps, the shape does not contribute to the extent or the cell size of the result. See [Number Shape](functors/Number-Shape.html).

A GDAL expression reads only rasters, so the features are rasterized first, on the same grid as the other inputs. `gdal raster create --like` creates an empty raster on the grid of an existing one, and `gdal vector rasterize --update` burns the features into it:

```bash
gdal raster create --like biomass.tif --burn -9999 --nodata -9999 --ot Float32 -o factor.tif
gdal vector rasterize municipalities.gpkg factor.tif --update -a factor --where "factor IS NOT NULL"
gdal raster calc -i "B=biomass.tif" -i "F=factor.tif" --calc "B * F" \
  --propagate-nodata --nodata -9999 --ot Float32 -o adjusted.tif
```

The cells covered by the features are the same in both tools, because Dinamica EGO rasterizes shapes with the GDAL library. The differences are in the steps around the rasterization:

| Aspect | Dinamica EGO | GDAL |
| --- | --- | --- |
| Grid | The grid of the maps or, without maps, the default grids of the shapes | Without `--update`, the extent of the layer unless `--extent` is given; `gdal raster calc` rejects inputs whose extents differ |
| Projection | Reprojected to the projection of the maps, with long segments subdivided | Not compared with the target raster: features in another CRS fall outside the grid. Use `gdal vector reproject` first |
| Null attribute | The cells are null | Burned as 0; exclude the features with `--where` |
| Text attribute | Decimal numbers are converted; any other text is an error | Numbers are converted; any other text is burned as 0 |
| Overlapping features | Merge Rule: Last, Add, Minimum or Maximum | The last feature, or `--add`; sort the features with `--sql` to obtain the minimum or the maximum |
| All touched cells | Use Cell Center Only set to No | `--all-touched` |
| Intermediate raster | None | A raster, or a GDALG file |

A nested pipeline of `gdal raster calc` accepts only raster steps, so it cannot contain `rasterize`. To avoid the intermediate raster, write the rasterization as a GDALG file with `gdal pipeline` and use that file as an input. The features are then rasterized each time the file is opened, and the grid is given explicitly:

```bash
gdal pipeline read municipalities.gpkg ! rasterize -a factor --where "factor IS NOT NULL" \
  --ot Float32 --nodata -9999 --init -9999 \
  --extent 500000,8000000,500010,8000010 --resolution 1,1 ! write factor.gdalg.json
```

#### Calculations with only shapes

A calculation without maps uses the [default grids](functors/Load-Shape.html#default-grid) of its shapes, defined by Default Cell Width and Default Cell Height in Load Shape.[^900] The default grid of a shape covers its extent, moved outwards to multiples of the cell size. The grids of the shapes are combined as the grids of maps: the union of their extents, with the smallest cell width and height. Every shape must define its default grid, and all shapes must have the same projection; otherwise the calculation is an error when it runs. When the calculation has a map, the default grids are ignored.

```
@charset = UTF-8
Script {{
    municipalityFactor := LoadShape {
        filename = "municipalities.gpkg",
        shapeAttributeName = $"(factor)",
        defaultCellWidth = 30,
        defaultCellHeight = 30
    };

    protectedAreas := LoadShape {
        filename = "protected.gpkg",
        defaultOutputValue = 1,
        defaultCellWidth = 30,
        defaultCellHeight = 30
    };

    // Factor of each municipality, outside the protected areas
    available := # [ if isNull(#protectedAreas) then #municipalityFactor else null ] .float32 -9999 .auto .none;

    SaveMap available "available.tif";
}};
```

In GDAL, the layers are rasterized with `--resolution`. The `--tap` option also moves the extent of a layer outwards to multiples of the resolution, but each layer keeps its own extent, and `gdal raster calc` rejects inputs whose extents differ. The extent covering all the layers is therefore calculated beforehand and given to each `gdal vector rasterize` with `--extent`:

```bash
GRID="--extent 499980,7999980,500310,8000310 --resolution 30,30"
gdal vector rasterize municipalities.gpkg factor.tif -a factor --where "factor IS NOT NULL" \
  --ot Float32 --nodata -9999 --init -9999 $GRID
gdal vector rasterize protected.gpkg protected.tif --burn 1 --init 0 --ot Byte $GRID
gdal raster calc -i "F=factor.tif" -i "P=protected.tif" --calc "P == 1 ? -9999 : F" \
  --nodata -9999 --ot Float32 -o available.tif
```

## What GDAL expresses more concisely

### Multiband rasters

GDAL broadcasts an expression over bands: with three-band inputs `A` and `B`, `--calc "A + B"` produces three output bands, and `sum(A)` or `avg(A)` aggregate the bands of one input.

Dinamica EGO computes the same results once the layers are extracted with [Extract Map Layer](functors/Extract-Map-Layer.html) and connected as separate maps. With the layers of the two inputs bound to `a1`, `a2`, `a3` and `b1`, `b2`, `b3`:

| GDAL | Dinamica EGO |
| --- | --- |
| `--calc "A + B"` on three-band inputs | `sums := #* [ { band1: #a1 + #b1, band2: #a2 + #b2, band3: #a3 + #b3 } ] .float32 .default .auto .none;` |
| `--flatten --calc "avg(A)"` | `average := # [ (#a1 + #a2 + #a3) / 3 ] .float32 .default .auto .none;` |

This is a difference in notation, not in what can be computed. The Dinamica EGO form grows with the number of bands, and each calculator accepts at most 100 maps.

### Coordinates

`_CENTER_X_` and `_CENTER_Y_` give the georeferenced coordinates of the pixel centre, in the CRS of the dataset. Dinamica EGO exposes the grid position (`line`, `column`) instead. The georeferenced position can be derived by connecting the output of [Extract Map Attributes](functors/Extract-Map-Attributes.html) as a table and combining `line` and `column` with the registration coordinate, registration cell and original cell size attributes.

The registration coordinate is a position on the grid measured from its top-left corner, and the registration cell is the position it corresponds to, where 0 is the top-left corner of the first cell. X increases with `column` and Y decreases with `line`. For a map without rotation, the coordinates of the centre of each cell are:

```
@charset = UTF-8
Script {{
    dem := LoadMap "dem.tif";

    // Only the basic attributes are needed.
    attributes := ExtractMapAttributes dem .no .no;

    // The map in Result Format defines the grid of the calculation.
    x := # [
        %attributes["registrationCoordinateX"]
            + (column - 0.5 - %attributes["registrationCellX"]) * %attributes["originalCellWidth"]
    ] .float64 .default .auto dem;

    y := # [
        %attributes["registrationCoordinateY"]
            - (line - 0.5 - %attributes["registrationCellY"]) * %attributes["originalCellHeight"]
    ] .float64 .default .auto dem;

    SaveMap x "x.tif";
    SaveMap y "y.tif";
}};
```

### Hyperbolic functions

muparser provides `sinh`, `cosh`, `tanh` and their inverses. Dinamica EGO builds them from `exp` and `ln`, for example `(exp(#x) - exp(-#x)) / 2` for `sinh`.

## What Calculate Map provides that GDAL does not

- **Values at other cells**, at coordinates computed in the expression.
- **Neighbourhoods inside the expression**, combined with conditionals, tables and other windows, anchored anywhere, and with user-defined aggregation through `nbReduce`.
- **Tables inside the expression**: exact, bound, closest-key and interpolated lookups, and multi-key joins, keyed on computed values.
- **Shapes inside the expression**, rasterized and reprojected to the grid of the maps, without an intermediate raster, or on a grid of their own when there are no maps.[^900]
- **Random numbers** drawn per cell.
- **Local variables and shared results** across several outputs.
- **Null semantics** applied consistently to every operator, conditional, table lookup and neighbourhood, with `?` for error recovery and `abort` for invalid states.
- **Alignment of inputs** with different extents and resolutions.
- **Range checking**: a value outside the range of the Cell Type becomes null instead of being clamped.
- **Scaling**: parallel evaluation, native compilation, and skipping the null cells of sparse maps when the expression allows it (see [Null-strict maps](Calculate-Functors.html#null-strict-maps)).

## Composing calculations

GDAL makes up for the narrower expression language by composing steps. A nested pipeline computes a derived raster on the fly and passes it to `gdal raster calc` as an input:

```bash
gdal raster calc \
  -i "SLOPE=[ read dem.tif ! slope ]" \
  -i "ASPECT=[ read dem.tif ! aspect ]" \
  --calc "(SLOPE >= 2) ? ASPECT : -9999" --nodata -9999 \
  -o result.tif
```

Steps can also be written as GDALG files, so they are evaluated lazily when the result is read.

Dinamica EGO composes calculations through the model graph. Calculators, other functors, submodels and containers such as [Repeat](functors/Repeat.html) and [For Each](functors/For-Each.html) connect through ports, and the graph also provides iteration and control flow that neither expression language has. Both tools therefore reach multi-step results. The difference is that a single Calculate Map expression already combines neighbourhood, table and random operations cell by cell, where GDAL needs a separate step for each of them, and some of them have no GDAL step at all.

## Statistics and regions defined by polygons

These calculations are made by other functors of the model, not by a map calculator expression. [Extract Categorical Map Attributes](functors/Extract-Categorical-Map-Attributes.html) accepts a shape as the classes of a map:[^900]

```
@charset = UTF-8
Script {{
    biomass := LoadMap "biomass.tif";

    // The values of the shape are the classes and must be 32-bit integers.
    municipalities := LoadShape { filename = "municipalities.gpkg", shapeAttributeName = $"(code)" };

    // Table with the attributes of the biomass, such as nonNullCells and meanCell, for each municipality
    attributes := ExtractCategoricalMapAttributes { map = biomass, categories = municipalities };

    SaveTable attributes "biomass_by_municipality.csv";
}};
```

GDAL has a command for this calculation, `gdal raster zonal-stats`:

```bash
gdal raster zonal-stats biomass.tif biomass_by_municipality.csv --of CSV \
  --zones municipalities.gpkg --include-field code --stat count --stat mean
```

| Aspect | Dinamica EGO | GDAL |
| --- | --- | --- |
| Unit of the statistics | The class: features with the same value are analyzed together | The feature: one result for each polygon |
| Overlapping polygons | Each cell belongs to one class, defined by the Merge Rule of the shape | Each polygon counts all its cells, including those shared with other polygons |
| Cells on the border | Cell center or all touched cells | Cell center, all touched cells, or weighted by the fraction covered (`--pixels fractional`, which requires GEOS 3.14) |
| Statistics | Counts, minimum, maximum, sum, mean, variance, standard deviation, mode, median and unique values | Similar, plus minority, weighted statistics and the position of the minimum and maximum |
| Different projection | Reprojected | A warning, and polygons without cells. Use `gdal vector reproject` first |
| Result | A table, usable in the expressions of the model | A vector dataset or a CSV file |

GDAL is the better choice when the polygons overlap and each one needs its own statistics, or when the polygons are small compared with the cells and fractional coverage matters. Dinamica EGO keeps the result inside the model, where a calculator can use it as a table.

Shapes also define the regions of [Region Manager](functors/Region-Manager.html) and [For Each Region](functors/For-Each-Region.html), which run part of a model for each region, with every map cropped to the region by [Regionalize Map](functors/Regionalize-Map.html).[^900] With GDAL, the equivalent is a script that runs the commands for each feature.

## Side-by-side examples

Each example below is complete: the EGO script and the GDAL commands read the same input files and write the same result, except where noted. The NoData value of every input with null cells is -9999. The same examples are shown with Python on [Map Algebra Compared with Python](Map-Algebra-Compared-With-Python.html#side-by-side-examples).

### Masked index

Same expressive power in both tools.

```
Script {{
    nir := LoadMap "nir.tif";
    red := LoadMap "red.tif";
    cloud := LoadMap "cloud.tif";

    ndvi := # [ if #cloud == 0 then (#nir - #red) / (#nir + #red) else null ] .float32 -9999 .auto .none;

    SaveMap ndvi "ndvi.tif";
}};
```

```bash
gdal raster calc -i "N=nir.tif" -i "R=red.tif" -i "C=cloud.tif" \
  --calc "C == 0 ? (N - R) / (N + R) : -9999" --propagate-nodata --nodata -9999 --ot Float32 -o ndvi.tif
```

### Focal statistic where a condition holds

One calculation in Dinamica EGO, and two steps in GDAL.

```
Script {{
    dem := LoadMap "dem.tif";
    landuse := LoadMap "landuse.tif";

    tpi := # [ if #landuse == 3 then #dem - nbAverage(#dem, 5, 5) else null ] .float32 -9999 .auto .none;

    SaveMap tpi "tpi.tif";
}};
```

```bash
gdal raster neighbors -i dem.tif --method mean --size 5 --kernel equal -o mean5.tif
gdal raster calc -i "D=dem.tif" -i "M=mean5.tif" -i "L=landuse.tif" \
  --calc "L == 3 ? D - M : -9999" --propagate-nodata --nodata -9999 --ot Float32 -o tpi.tif
```

The results are the same except in the two outermost lines and columns of the map, where the window crosses the edge: Dinamica EGO mirrors the cells outside the map, and `gdal raster neighbors` does not.

### Table-driven, stochastic allocation

`probability.csv` holds the transition probability for each pair of land-use class and elevation zone, with both key columns marked with `*` in its header, and `zones.csv` maps the lower bound of each elevation range to its zone.

```
Script {{
    landuse := LoadMap "landuse.tif";
    elevation := LoadMap "elevation.tif";
    probability := LoadTable "probability.csv";
    zones := LoadLookupTable "zones.csv";

    allocated := ## [
        let _p: (%probability[[#landuse, %zones[<= #elevation]]]) ? 0 in
        if rand < _p then 1 else 0
    ] .uint8 255 .auto .none;

    SaveMap allocated "allocated.tif";
}};
```

GDAL has no equivalent: its expressions cannot query tables or draw random numbers.

### Vector mask and attribute

`protected.gpkg` holds the protected areas, which are excluded from the result. `municipalities.gpkg` holds a numeric attribute, `factor`, which is null in some municipalities; those municipalities are null in the result. The features of each file do not overlap, and both files use the projection of `biomass.tif`.

```
@charset = UTF-8
Script {{
    biomass := LoadMap "biomass.tif";
    protectedAreas := LoadShape { filename = "protected.gpkg", defaultOutputValue = 1 };
    municipalityFactor := LoadShape { filename = "municipalities.gpkg", shapeAttributeName = $"(factor)" };

    result := # [
        if isNull(#protectedAreas) then #biomass * #municipalityFactor else null
    ] .float32 -9999 .auto .none;

    SaveMap result "result.tif";
}};
```

```bash
# Factor of each municipality; NoData where there is none
gdal raster create --like biomass.tif --burn -9999 --nodata -9999 --ot Float32 -o factor.tif
gdal vector rasterize municipalities.gpkg factor.tif --update -a factor --where "factor IS NOT NULL"

# 1 inside the protected areas, 0 outside
gdal raster create --like biomass.tif --burn 0 --nodata none --ot Byte -o protected.tif
gdal vector rasterize protected.gpkg protected.tif --update --burn 1

gdal raster calc -i "B=biomass.tif" -i "F=factor.tif" -i "P=protected.tif" \
  --calc "(P == 1 || B == -9999 || F == -9999) ? -9999 : B * F" \
  --nodata -9999 --ot Float32 -o result.tif
```

One calculation in Dinamica EGO, and five steps with two intermediate rasters in GDAL.

## Parallel execution

Dinamica EGO parallelizes a map calculation without any change to the expression. The cells of the result are divided into contiguous ranges, one per task, and the tasks run on the workers described in [Parallel Execution](Parallel-Execution.html); the number of tasks follows the [granularity](Parallel-Execution.html#granularity). Each task has its own copy of the local variables. This is safe for every expression because a calculator expression only computes the value of its own cell: it reads the input maps, tables and values, but cannot write to another cell or keep state between cells.

The calculation runs on a single task when the input maps cannot be read in parallel or the result cannot be written in parallel, and when it visits only the non-null cells of a sparse null-strict map (see [Null-strict maps](Calculate-Functors.html#null-strict-maps)). When accelerator devices are enabled, an expression that is complex enough and compatible with them can run on an OpenCL device instead; expressions that use `nbReduce` are not compatible.

The `gdal raster calc` documentation does not describe parallel evaluation of the expression, and the expression should be assumed to run on one thread. GDAL's parallel options apply to other stages of the processing:

| Option | What runs in parallel |
| --- | --- |
| `--co NUM_THREADS=ALL_CPUS` (GeoTIFF) or the `GDAL_NUM_THREADS` configuration option | Compression and decompression of blocks |
| `gdalwarp -multi -wo NUM_THREADS=ALL_CPUS` | Reprojection and resampling |

To evaluate an expression on several processors with GDAL, split the output into windows, run one `gdal raster calc` process per window and assemble the results, for example with `gdalbuildvrt`. Windows used by neighbourhood steps such as `gdal raster neighbors` must overlap by half the window size, and the overlap must be removed when the results are assembled.

## Beyond expressive power

Expressive power is only one criterion. GDAL supports far more formats, runs anywhere GDAL is installed, and evaluates pipelines lazily. Dinamica EGO compiles expressions to native code when the optional native expression support package is installed, skips the null cells of sparse maps when the expression allows it (see [Null-strict maps](Calculate-Functors.html#null-strict-maps)), and integrates the calculation into a model with iteration, calibration and submodels.

## Using GDAL with a Dinamica EGO model

Dinamica EGO reads and writes maps through GDAL, so the results of GDAL commands can be loaded into a model with [Load Map](functors/Load-Map.html), and the maps a model saves with [Save Map](functors/Save-Map.html) can be processed by GDAL commands. Load Map also accepts URLs, `s3://` locations, GDAL virtual filesystem paths starting with `vsi://` and STACIT queries. To combine a GDAL step with a model, run the command before or after the model, or move the calculation into Calculate Map.

## See also

- [Map Algebra Compared with Python](Map-Algebra-Compared-With-Python.html)
- [Calculate Functors — Complete Operator Documentation](Calculate-Functors.html)
- [Calculate Map](functors/Calculate-Map.html)
- [Calculate Multiple Maps](functors/Calculate-Multiple-Maps.html)
- [Load Shape](functors/Load-Shape.html) and [Number Shape](functors/Number-Shape.html)
- [Image Virtualization](Image-Virtualization.html)
- [Parallel Execution](Parallel-Execution.html)
- [gdal raster calc](https://gdal.org/programs/gdal_raster_calc.html), [gdal raster neighbors](https://gdal.org/programs/gdal_raster_neighbors.html), [gdal raster reclassify](https://gdal.org/programs/gdal_raster_reclassify.html), [gdal vector rasterize](https://gdal.org/programs/gdal_vector_rasterize.html) and [gdal raster zonal-stats](https://gdal.org/programs/gdal_raster_zonal_stats.html) in the GDAL documentation

[^900]: Available in Dinamica EGO 9.0.0 and later versions. Version 9.0.0 is currently under development, and details may change before release.
{% endraw %}
