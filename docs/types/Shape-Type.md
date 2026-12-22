---
title: "Shape Type"
nav_order: 38
parent: "Type System"
grand_parent: "Core Concepts"
since: "9.0.0"
since_build: "9.0.0-devel-3"
development: true
---
{% include development_banner.html %}
{% raw %}
# Shape Type

A **Shape** is a set of vector features — points, lines or polygons — loaded into memory by [Load Shape](../functors/Load-Shape.html), each feature associated with a value: the value of a numeric attribute, of a text attribute whose values are decimal numbers, or a constant. A shape also keeps the projection of its source and the options that define how its features cover cells: whether only the cell centers or all touched cells are considered, and how the values of overlapping features are combined.

A shape has no grid of its own. It is used as an image in [Calculate Map](../functors/Calculate-Map.html), [Calculate Categorical Map](../functors/Calculate-Categorical-Map.html) and [Calculate Multiple Maps](../functors/Calculate-Multiple-Maps.html), through [Number Shape](../functors/Number-Shape.html), where it is rasterized in the grid defined by the maps of the calculation and reprojected to their projection, if necessary. A shape cannot be used where a [Map](Map-Type.html) is expected. A shape can also define the classes in [Extract Categorical Map Attributes](../functors/Extract-Categorical-Map-Attributes.html) and the regions of [Region Manager](../functors/Region-Manager.html) and [For Each Region](../functors/For-Each-Region.html), whose values must then be 32-bit integers. Its default grid, defined by [Load Shape](../functors/Load-Shape.html), is used only where no map defines the grid, as in a calculation whose images are all shapes.

## GUI Editor

Input [ports](../Functors-And-Ports.html#ports) of type Shape are non-editable, so a shape cannot be defined using an editor in the graphical interface. A Shape value must always come from connecting the output of [Load Shape](../functors/Load-Shape.html).

## EGO Script

For the same reason, input [ports](../Functors-And-Ports.html#ports) of type Shape cannot receive a constant in [EGO Script](../EGO-Script.html) — see [Constants](../EGO-Script.html#constants). A Shape is always obtained by calling [Load Shape](../functors/Load-Shape.html), and reused by referencing the variable bound to its output:

```
landUse := LoadCategoricalMap "c:/data/land_use.tif";
municipalities := LoadShape { filename = "c:/data/municipalities.shp", shapeAttributeName = $"(density)" };

// Estimates the number of inhabitants of each urban cell (class 3) of 0.01 square kilometer from the population
// density of the municipality that covers it.
population := # [ if #landUse = 3 then #municipalities * 0.01 else null ] .float32 .default .auto .none;
```

## Automatic Conversions

- **Converted from**: None.
- **Converted to**: [Categorical Map Or Shape Type](Categorical-Map-Or-Shape-Type.html), which never fails, and the sequencing conversion to [None Type](None-Type.html) — used to force execution order via `sequenceInput`/`sequenceOutput` ports, not to transform a value.

See [Type System](../Type-System.html).
{% endraw %}
