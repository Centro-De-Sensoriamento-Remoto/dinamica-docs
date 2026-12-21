---
title: "Categorical Map Or Shape Type"
nav_order: 34
parent: "Type System"
grand_parent: "Core Concepts"
since: "9.0.0"
since_build: "9.0.0-devel-3"
development: true
---
{% include development_banner.html %}
{% raw %}
# Categorical Map Or Shape Type

A **Categorical Map Or Shape** is a value that is either a [Categorical Map](Categorical-Map-Type.html) or a [Shape](Shape-Type.html), used where both can define the class of each cell of a map. It is accepted by the Categories input of [Extract Categorical Map Attributes](../functors/Extract-Categorical-Map-Attributes.html) and by the Regions input of [Region Manager](../functors/Region-Manager.html) and [For Each Region](../functors/For-Each-Region.html).

A categorical map defines the classes through its cell values. A shape defines them through the values of its features, rasterized in the grid of the map being analyzed; in this case the values must be 32-bit integers.

## GUI Editor

Input [ports](../Functors-And-Ports.html#ports) of type Categorical Map Or Shape are non-editable. The value always comes from connecting the output of a functor that produces a categorical map, such as [Load Categorical Map](../functors/Load-Categorical-Map.html), or a shape, such as [Load Shape](../functors/Load-Shape.html).

## EGO Script

For the same reason, input [ports](../Functors-And-Ports.html#ports) of type Categorical Map Or Shape cannot receive a constant in [EGO Script](../EGO-Script.html) — see [Constants](../EGO-Script.html#constants). The value is given by referencing a variable bound to a categorical map or to a shape:

```
@charset = UTF-8
Script {{
    landscape := LoadMap "c:/data/landscape.tif";

    municipalities := LoadShape { filename = "c:/data/municipalities.shp", shapeAttributeName = $"(code)" };

    // Calculates the attributes of the landscape for each municipality.
    attributes := ExtractCategoricalMapAttributes { map = landscape, categories = municipalities };
}};
```

## Automatic Conversions

- **Converted from**: [Categorical Map Type](Categorical-Map-Type.html) and [Shape Type](Shape-Type.html). Both conversions never fail and keep the original value.
- **Converted to**: None, apart from the sequencing conversion to [None Type](None-Type.html).

See [Type System](../Type-System.html).
{% endraw %}
