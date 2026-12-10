---
title: "Number And Name Map"
nav_order: 60
parent: "Map Algebra Functors"
grand_parent: "Functor List"
---
{% raw %}
# Number And Name Map

## Description

Placeholder used to register a map under both a number and a name in the environment of the container it is placed inside. This functor produces no output itself: the enclosing container inspects its input ports and performs the actual registration.

This functor can be placed inside [Create Cube Map](Create-Cube-Map.html).

## Inputs

| Name | Type | Description |
| --- | --- | --- |
| Map | [Map Type](../types/Map-Type.html) | Map to register in the environment. |
| Map Name | [Name Type](../types/Name-Type.html) | Name under which the map will be known in the environment. |

## Optional Inputs

| Name | Type | Description | Default Value |
| --- | --- | --- | --- |
| Map Number | [Non Negative Integer Value Type](../types/Non-Negative-Integer-Value-Type.html) | Number under which the map will be known inside the container. | 0 |

## Outputs

None.

## Group

[Map Algebra Supplementary](../Functor-List.html#map-algebra-supplementary)

## Notes

This functor's banner shows "Map" followed by the values of Map Name and Map Number.

Placing this functor inside a container it is not designed for reports a warning, since it has no effect there.

## Example

In EGO Script, the name comes before the number:

```
@charset = UTF-8
Script {{
    elevation := LoadMap "elevation.tif";
    slope := LoadMap "slope.tif";
    distanceToRoads := LoadMap "distance_to_roads.tif";

    // Stack the maps as the layers of a cube, in the order given by the numbers.
    variables := CreateCubeMap .float32 -9999 {{
        NumberAndNameMap elevation "elevation" 1;
        NumberAndNameMap slope "slope" 2;
        NumberAndNameMap distanceToRoads "distance_to_roads" 3;
    }};

    SaveMap variables "variables.tif";
}};
```

## Internal Name

NumberAndNameMap
{% endraw %}
