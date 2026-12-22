---
title: "Number Shape"
nav_order: 63
parent: "Map Algebra Functors"
grand_parent: "Functor List"
since: "9.0.0"
since_build: "9.0.0-devel-3"
development: true
---
{% include development_banner.html %}
{% raw %}
# Number Shape

## Description

Placeholder used to register a shape, loaded by [Load Shape](Load-Shape.html), under a given number in the map calculator it is placed inside. In the expression, the shape is an image identified by `i` followed by the number, the same identifiers used by the maps registered with [Number Map](Number-Map.html). This functor produces no output itself: the enclosing container inspects its input ports and performs the actual registration.

This functor can be placed inside [Calculate Map](Calculate-Map.html), [Calculate Categorical Map](Calculate-Categorical-Map.html) and [Calculate Multiple Maps](Calculate-Multiple-Maps.html).

## Inputs

| Name | Type | Description |
| --- | --- | --- |
| Shape | [Shape Type](../types/Shape-Type.html) | Shape to register in the container. |
| Shape Number | [Positive Integer Value Type](../types/Positive-Integer-Value-Type.html) | Number under which the shape will be known inside the container. |

## Optional Inputs

None.

## Outputs

None.

## Group

[Map Algebra Supplementary](../Functor-List.html#map-algebra-supplementary)

## Notes

### Rasterization in the grid of the calculation

The shape is rasterized in the grid defined by the maps of the calculation: the maps registered by [Number Map](Number-Map.html) and the map connected to Result Format. The shape does not contribute to the extent, the cell size or the rotation of that grid. A calculation whose only images are shapes uses the [default grids](Load-Shape.html#default-grid) of the shapes, which must all define one and have the same projection; otherwise the calculation is an error when it runs.

The cells of the shape are the ones [Rasterize Shape](Rasterize-Shape.html) would produce on the same grid with the same options. Cells not covered by any feature are null. See [Load Shape](Load-Shape.html) for the options that define the value of each cell.

When the projection of the shape differs from the projection of the maps, the features are reprojected to it before they are rasterized. Long segments are subdivided before the reprojection, so that they follow the curves they become in the projection of the maps. The reprojection is done once for each projection and reused by the following calculations, such as the steps of a loop. A shape or a map without projection can only be used with shapes and maps that also have no projection.

### Identifiers

A number cannot be used by a Number Map and a Number Shape of the same calculator. Every image operator accepts a shape, including the neighborhood functions and `iX[line, col]`.

In the abbreviated syntax, a shape is referenced by its variable name prefixed with `#`, as a map. The hook created when the script is read is a Number Shape or a Number Map, according to the type of the variable. See [Calculator functor shorthand](../EGO-Script.html#calculator-functor-shorthand).

### Other notes

This functor's banner shows "Shape" followed by the value of Shape Number.

Reports a warning if Shape Number is provided through a connection rather than as a constant.

Placing this functor inside a container it is not designed for reports a warning, since it has no effect there.

## Internal Name

NumberShape

## Usage examples

Keeping only the cells of a land use map inside protected areas, stored in a GeoPackage:

```
landUse := LoadCategoricalMap { filename = "land_use.tif" };

// Every cell inside a protected area receives 1.
protectedAreas := LoadShape { filename = "protected_areas.gpkg", defaultOutputValue = 1 };

result := CalculateCategoricalMap { expression = [ if isNull(i2) then null else i1 ], cellType = .int8 } {{
    NumberMap landUse 1;

    NumberShape protectedAreas 2;
}};
```
{% endraw %}
