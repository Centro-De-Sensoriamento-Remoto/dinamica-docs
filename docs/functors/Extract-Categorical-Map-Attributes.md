---
title: "Extract Categorical Map Attributes"
nav_order: 29
parent: "Map Algebra Functors"
grand_parent: "Functor List"
---
{% raw %}
# Extract Categorical Map Attributes

## Description

Calculates basic statistics from a map for each class delimited by a categorical map or by a shape, returning them as a table indexed jointly by attribute and class. All layers of the map are analyzed together, and the resulting table refers to them jointly.

## Inputs

| Name | Type | Description |
| --- | --- | --- |
| Map | [Map Type](../types/Map-Type.html) | Map whose attributes will be extracted. |
| Categories | [Categorical Map Or Shape Type](../types/Categorical-Map-Or-Shape-Type.html)[^900] | Categorical map or shape whose values delimit the calculation area for each class in Map. Before 9.0.0, this input was named Categorical Map (`categoryMap`) and accepted only categorical maps; the previous name is still accepted in scripts. |

## Optional Inputs

| Name | Type | Description | Default Value |
| --- | --- | --- | --- |
| Extract Statistical Attributes | [Boolean Value Type](../types/Boolean-Value-Type.html) | If true, statistical attributes (mean, variance, standard deviation, mode, median, unique count) are also extracted. | Yes |

## Outputs

| Name | Type | Description |
| --- | --- | --- |
| Attributes | [Table Type](../types/Table-Type.html) | Table of extracted attributes, keyed by attribute and by class. |

## Group

[Map Algebra](../Functor-List.html#map-algebra)

## Notes

Attributes has columns "Attribute" (key, the attribute's numeric code) and "Category" (key, the class value from Categories), with the corresponding statistic in the "Value" data column.

Each attribute has a predefined name that can be used to retrieve it by name (rather than by numeric key) in [Calculate Map](Calculate-Map.html), [Calculate Categorical Map](Calculate-Categorical-Map.html), [Calculate Multiple Maps](Calculate-Multiple-Maps.html), [Calculate Value](Calculate-Value.html), and the lookup table calculators.

If an attribute cannot be determined for a class, its entry is omitted from Attributes rather than being filled with a placeholder. Minimum and maximum values are only determined when the class has at least one non-null cell.

When Categories is a sparse map, only its non-null cells are visited; the cells where it is null are skipped.[^8150] When Categories is a GeoTIFF (`.tif`) map kept on disk and read on demand, as with the storage mode Prefer Disk, whose file leaves out the blocks of null cells, only the blocks stored in the file are visited, also when Categories is virtualized to match the format of Map.[^900] The results are the same as for a dense map, including the number of null cells of each class.

### Shapes as categories

When Categories is a shape, loaded by [Load Shape](Load-Shape.html), the shape is rasterized in the grid of Map, using the rasterization rule, merge rule and null value defined in Load Shape. The extent of the shape does not change the grid, and the shape is reprojected to the projection of Map when the projections differ. Cells outside every feature, and cells of features whose attribute is null, have null classes and are ignored. Only the blocks of 256 by 256 cells that intersect the envelope of a feature are visited, so a shape covering a small part of Map takes a small part of the time.[^900]

The values of the shape must be 32-bit integers. A shape whose values come from a real or 64-bit integer field is accepted when all its values, and its null value, are integers within the 32-bit range; otherwise the calculation fails. With the merge rules Add, Minimum and Maximum, the value combined in the cells covered by overlapping features is the class of those cells, like any other value. With Last, each such cell belongs only to the class of the last feature covering it.[^900]

Dynamic attributes, computed across all non-null cells of all layers within each class:

| Key | Predefined Name | Description |
| --- | --- | --- |
| 8 | "nullCells" | number of null cells |
| 9 | "nonNullCells" | number of non-null cells |
| 10 | "minCell" | minimum value (excluding null cells) |
| 11 | "maxCell" | maximum value (excluding null cells) |
| 12 | "cellSum" | sum of the values (excluding null cells) |

Statistical attributes (present only when Extract Statistical Attributes is true), computed across all non-null cells of all layers within each class:

| Key | Predefined Name | Description |
| --- | --- | --- |
| 13 | "meanCell" | average (excluding null cells) |
| 14 | "cellVar" | variance (excluding null cells) |
| 15 | "cellStd" | standard deviation (excluding null cells) |
| 16 | "modeCell" | mode (excluding null cells) |
| 17 | "medianCell" | median (excluding null cells) |
| 18 | "uniqueCells" | total unique occurrences (excluding null cells) |

## Internal Name

ExtractCategoricalMapAttributes

[^8150]: Available in Dinamica EGO 8.15.0 and later versions. Version 8.15.0 is a development version, superseded by development version 9.0.0. Details may change before release.

[^900]: Available in Dinamica EGO 9.0.0 and later versions. Version 9.0.0 is currently under development, and details may change before release.

{% endraw %}
