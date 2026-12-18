---
title: "Shape Filename"
nav_order: 71
parent: "Map Algebra Functors"
grand_parent: "Functor List"
since: "9.0.0"
since_build: "9.0.0-devel-3"
development: true
---
{% include development_banner.html %}
{% raw %}
# Shape Filename

## Description

Declares a filename referring to a file containing vector features (a shape) that can be reused as the input to more than one functor, instead of repeating the same constant throughout the model.

## Inputs

| Name | Type | Description |
| --- | --- | --- |
| Constant | [Shape Filename Type](../types/Shape-Filename-Type.html) | Value or constant representing a shape filename. |

## Optional Inputs

None.

## Outputs

| Name | Type | Description |
| --- | --- | --- |
| Object | [Shape Filename Type](../types/Shape-Filename-Type.html) | Value or constant representing a shape filename, provided as the functor input. |

## Group

[Map Algebra Supplementary](../Functor-List.html#map-algebra-supplementary)

## Notes

Can be used to pass a constant filename to more than one functor, or to connect two or more functors.

## Internal Name

ShapeFilename
{% endraw %}
