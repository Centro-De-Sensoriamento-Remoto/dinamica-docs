---
title: "Load Shape"
nav_order: 6
parent: "Input / Output Functors"
grand_parent: "Functor List"
since: "9.0.0"
since_build: "9.0.0-devel-3"
development: true
---
{% include development_banner.html %}
{% raw %}
# Load Shape

## Description

Loads vector features (a shape) from a shapefile or any other vector format supported by the GDAL/OGR library, such as GeoPackage, GeoJSON or KML. The loaded shape is used as an image in [Calculate Map](Calculate-Map.html), [Calculate Categorical Map](Calculate-Categorical-Map.html) and [Calculate Multiple Maps](Calculate-Multiple-Maps.html), through [Number Shape](Number-Shape.html), and as the categories of [Extract Categorical Map Attributes](Extract-Categorical-Map-Attributes.html), and as the regions of [Region Manager](Region-Manager.html) and [For Each Region](For-Each-Region.html).

Each feature defines the value of the cells it covers: the value of a numeric or text attribute, or a constant value.

## Inputs

| Name | Type | Description |
| --- | --- | --- |
| Filename | [Shape Filename Type](../types/Shape-Filename-Type.html) | Name and path of the file to load. If no path is given, the file is located relative to the Workdir, or to the model script when there is none. It accepts the same URLs, archives and `s3://`, `mem://` and `vsi://` locations as [Load Map](Load-Map.html). |

## Optional Inputs

| Name | Type | Description | Default Value |
| --- | --- | --- | --- |
| Null Value | [Null Value Type](../types/Null-Value-Type.html) | Null value of the cells not covered by any feature and of the cells covered by features whose attribute is null. When .default, the default null value of the cell type is used. | .default |
| Shape Attribute Name | [String Type](../types/String-Type.html) | Name of the numeric or text attribute that defines the value of the cells covered by each feature. The values of a text attribute must be decimal numbers or empty; see [Text attributes](#text-attributes). Cannot be used together with Default Output Value; exactly one of the two must be given. | .none |
| Default Output Value | [Real Value Type](../types/Real-Value-Type.html) | Value of the cells covered by all features. Cannot be used together with Shape Attribute Name; exactly one of the two must be given. | .none |
| Suffix Digits | [Non Negative Integer Value Type](../types/Non-Negative-Integer-Value-Type.html) | Number of digits used to render Step as a filename suffix. If Step needs more digits than this, it is used unmodified. If zero, no suffix is added. This is an advanced port. | 0 |
| Use Cell Center Only | [Boolean Value Type](../types/Boolean-Value-Type.html) | If true, only the cells whose centers are covered by a feature receive its value. If false, all cells touched by the feature receive its value. Points and lines always mark the cells along their path. | Yes |
| Merge Rule | [Enum Type](../types/Enum-Type.html) | Rule used to combine the values of features that cover the same cell: Last uses the value of the last feature in the order of the source; Add uses the sum of the values; Minimum and Maximum use the smallest and the largest value. | Last |
| Layer Name | [String Type](../types/String-Type.html) | Layer of the data source containing the features. Cannot be used together with Select Statement. When neither is given, the first layer is used. | .none |
| Select Statement | [String Type](../types/String-Type.html) | SQL statement evaluated against the data source to produce a virtual layer containing the features. Cannot be used together with Layer Name. | .none |
| Where Statement | [String Type](../types/String-Type.html) | SQL WHERE expression selecting the features of the layer that are loaded. | .none |
| Step | [Non Negative Integer Value Type](../types/Non-Negative-Integer-Value-Type.html) | Current step or model iteration, appended to Filename as a numeric suffix; automatically bound to the innermost compatible container. This is an advanced port. | .none |
| Workdir | [Workdir Type](../types/Workdir-Type.html) | Work directory Filename is relative to. It accepts the same locations as the Folder input of [Workdir](Workdir.html): a folder, an archive, a URL, and so on. When not bound, the directory containing the script is used. This is an advanced port. | .none |
| Default Cell Width | [Real Value Type](../types/Real-Value-Type.html) | Cell width of the default grid of the shape, in the unit of the projection of the shape. Must be given together with Default Cell Height. See [Default grid](#default-grid). | .none |
| Default Cell Height | [Real Value Type](../types/Real-Value-Type.html) | Cell height of the default grid of the shape, in the unit of the projection of the shape. Must be given together with Default Cell Width. See [Default grid](#default-grid). | .none |

## Outputs

| Name | Type | Description |
| --- | --- | --- |
| Shape | [Shape Type](../types/Shape-Type.html) | Loaded features. |

## Group

[Input / Output](../Functor-List.html#input--output)

## Notes

### Cell type

The cell type of the shape depends on where the values come from:

- An attribute of 32-bit integers gives Signed 32 Bit Integer cells. Attributes of 64-bit integers and of real numbers give IEEE 754 64 Bit Real cells. A 64-bit integer that cannot be represented exactly by a 64-bit real is rounded, and a warning is reported.
- A Default Output Value that is an integer representable by Signed 32 Bit Integer gives Signed 32 Bit Integer cells. Any other value gives IEEE 754 64 Bit Real cells.

- A text attribute gives Signed 32 Bit Integer cells when all its values are integers representable by that type, and IEEE 754 64 Bit Real cells otherwise.

Attributes that are neither numeric nor text, such as dates, are rejected.

### Text attributes

The values of a text attribute are converted to numbers, so codes stored as text can be used without a Select Statement:

- Spaces around the value are ignored.
- Only plain decimal notation is accepted: an optional sign, digits and, optionally, a point followed by digits, such as `12`, `-3`, `+4`, `007`, `2.5` and `.5`. Scientific notation (`1e3`), the decimal comma (`1,5`), `inf`, `nan`, hexadecimal numbers (`0x1A`) and any other text are errors.
- A value whose absolute value is 2^53 or greater is an error, since it cannot be represented exactly by a 64-bit real number.
- An empty value, or one with only spaces, is null, as a feature whose attribute is null.
- Different texts that represent the same number, such as `01` and `1`, give the same value; as categories or regions, they are the same category or region.

[Rasterize Shape](Rasterize-Shape.html) converts text attributes with the rules of GDAL, which turn text that is not a number into 0 without reporting an error.

### Null attributes and overlapping features

A feature whose attribute is null makes the cells it covers null. With the Merge Rule Last, this happens only when that feature is the last one covering the cell. With Add, Minimum and Maximum, a cell covered by such a feature is always null.

With Last, the result depends on the order of the features in the source.

### Using the shape in calculations

The shape is rasterized only when a calculator uses it, in the grid defined by the maps of the calculation. Its cells are the same that [Rasterize Shape](Rasterize-Shape.html) would produce on that grid with the same options. The shape does not contribute to the extent, the cell size or the rotation of a calculation that has maps, through [Number Map](Number-Map.html) or the Result Format port. A calculation without maps uses the default grids of its shapes; see [Default grid](#default-grid). When the projection of the shape differs from the projection of the maps, the shape is reprojected to it. See [Number Shape](Number-Shape.html).

### Default grid

Default Cell Width and Default Cell Height define the default grid of the shape, used only where no map defines the grid: [Get Region Info](Get-Region-Info.html) and [Get All Regions Info](Get-All-Regions-Info.html) when the regions are defined by the shape, and [Calculate Map](Calculate-Map.html), [Calculate Categorical Map](Calculate-Categorical-Map.html) and [Calculate Multiple Maps](Calculate-Multiple-Maps.html) when all their images are shapes. Its projection is the projection of the shape. Its corners are the corners of the extent of the shape moved outwards to multiples of the cell width and height, so the cells of the default grid line up with the cells of maps of the same cell size whose corners are also on these multiples. It always has at least one line and one column. Enabling one of the two ports enables the other, and the values must be positive.

A calculation whose images are all shapes combines their default grids as the grids of maps are combined: the union of the extents, with the smallest cell width and height. All the shapes must have the same projection and define their default grids; otherwise the calculation is an error when it runs. When the calculation has a map, the default grids are ignored.

The regions of a shape regionalize each map in the grid of that map, without the default grid. See [Regions defined by a shape](Region-Manager.html#regions-defined-by-a-shape).

### Memory

All the features are kept in memory. A reprojected copy of the features is kept for each projection the shape is used with.

### Filenames

If Step is .none, the loaded filename has no numeric suffix.

To read several shapes from the same archive or URL, place the loaders inside a [Workdir](Workdir.html). A relative Filename is then resolved against it. A complete Filename (a full path, URL, `s3://`, `mem://` or `vsi://` location) ignores the Workdir.

## Internal Name

LoadShape

## Usage examples

Estimating the number of inhabitants of the urban cells of a land use map, from the population density of each municipality stored in a shapefile:

```
// Land use map with cells of 100 m x 100 m (0.01 square kilometer), in which class 3 is urban.
landUse := LoadCategoricalMap { filename = "land_use.tif" };

// The value of each cell is the population density, in inhabitants per square kilometer, of the municipality that
// covers its center.
municipalities := LoadShape { filename = "municipalities.shp", shapeAttributeName = $"(density)" };

// Each urban cell receives the density of its municipality times the area of the cell; the other cells are null.
population := CalculateMap { expression = [ if i1 = 3 then i2 * 0.01 else null ], cellType = .float32 } {{
    NumberMap landUse 1;

    NumberShape municipalities 2;
}};
```

The same calculation using the abbreviated syntax:

```
population := # [ if #landUse = 3 then #municipalities * 0.01 else null ] .float32 .default .auto .none;
```
{% endraw %}
