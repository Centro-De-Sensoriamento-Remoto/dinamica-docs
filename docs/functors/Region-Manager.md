---
title: "Region Manager"
nav_order: 6
parent: "Region Functors"
grand_parent: "Functor List"
---
{% raw %}
# Region Manager

## Description

This container builds a region manager from a categorical map whose classes identify regions, or from a shape whose values identify regions, and makes it available to the functors nested inside it. The region manager splits a global map into the map of each region, and merges regional maps back together into a global map, so each region can be processed independently. Unlike [For Each Region](For-Each-Region.html), this container does not iterate over the regions — it runs its contents once, with the region manager available to whichever region-aware functors are nested inside, directly or through a [Region](Region.html).

## Inputs

| Name | Type | Description |
| --- | --- | --- |
| Regions | [Categorical Map Or Shape Type](../types/Categorical-Map-Or-Shape-Type.html) | Map or shape of subregions, such as countries, states, or counties. The cells that make up a region do not need to be contiguous. A shape is accepted since version 9.0.0.[^900] |

## Optional Inputs

| Name | Type | Description | Default Value |
| --- | --- | --- | --- |
| Border Cells | [Non Negative Integer Value Type](../types/Non-Negative-Integer-Value-Type.html) | Number of lines and columns added as an extra border around each region in its regional maps. | 0 |

## Outputs

None.

## Internal Outputs

| Name | Type | Description |
| --- | --- | --- |
| Region Manager | [Region Manager Type](../types/Region-Manager-Type.html) | The region manager holding the regions. |

## Group

[Region](../Functor-List.html#region)

## Notes

When Border Cells is greater than zero, the bounds of each region are increased by "2 \* Border Cells" lines and columns.

When the null value of the region map is not a region, the cells known to be null are not visited to find the bounds of the regions: the null cells of a sparse map, and the blocks left out of the file of a GeoTIFF (`.tif`) map kept on disk and read on demand, as with the storage mode Prefer Disk, also when the map is virtualized.[^900]

The region manager keeps the bounds of every region. When the region map has at most 100,000 regions and the bounds of the regions, including the border, add up to no more cells than the region map has, the mask of each region is created in advance, when the region manager is created. Otherwise, the mask of a region is created each time a functor uses it, such as [Regionalize Map](Regionalize-Map.html), [Get Region Info](Get-Region-Info.html) or [Merge Regional Maps](Merge-Regional-Maps.html), and is not kept. This avoids creating and storing a mask for every region of maps with very many regions, or with regions whose bounds overlap. In this case, the region manager keeps the region map while it exists. [Get All Regions Info](Get-All-Regions-Info.html) never creates the masks.

When a map being regionalized has the projection and the cell size of the region map, no rotation, and cells that line up with the cells of the region map, its cells are copied directly, and the cells of a region whose mask is created on demand are read from the region map without creating the mask. The extents of the two maps may differ. A map on another grid is resampled, together with the mask of the region, to a grid that covers both, with the smallest cell size.[^900]

Every [Merge Regional Maps](Merge-Regional-Maps.html) or [Merge Regional Categorical Maps](Merge-Regional-Categorical-Maps.html) that reads from this container's region manager must have a matching [Regional Map](Regional-Map.html) or [Regional Categorical Map](Regional-Categorical-Map.html) registering a map under the same name in that same region manager — otherwise the model reports an error. The reverse also holds: a [Regional Map](Regional-Map.html) or [Regional Categorical Map](Regional-Categorical-Map.html) with no matching merge functor is reported with a warning, since it registers a map that nothing reads back. Registering two maps under the same name for the same region manager is likewise reported with a warning.

### Regions defined by a shape

Regions can be defined by a shape loaded by [Load Shape](Load-Shape.html), in place of a categorical map.[^900]

- Each value of the features is a region; features with the same value form one region. The values must be 32-bit integers. Features whose value is null, or equal to the null value of the shape, form no region, as the null cells of a region map.
- The merge rule of the shape cannot be Add, which is reported as an error: with Add, the value of a cell covered by several features can be a value that no feature has.
- The regions are kept as features. Nothing is rasterized to create the region manager, and the masks are never kept.
- [Regionalize Map](Regionalize-Map.html) and [Regionalize Categorical Map](Regionalize-Categorical-Map.html) rasterize the region in the grid of the map being regionalized, reprojecting the features when the projection of the map is different. The regional map covers the envelopes of the features of the region, moved outwards to the cells of the map, plus Border Cells, in cells of that map, limited to the extent of the shape. It always has at least one line and one column.
- To create the mask, every feature that crosses the regional map takes part, whatever its value, with the merge rule of the shape. Where a feature of another region, or a feature with a null value, prevails over a feature of the region, the cell does not belong to the region. Each cell belongs to at most one region, as with a region map.
- A region whose features cover no cell of a map (for example, a polygon smaller than a cell, rasterized by cell center) still exists. Its regional map has cells, and none of them belongs to the region. [For Each Region](For-Each-Region.html) runs for it as for any other region.
- [Merge Regional Maps](Merge-Regional-Maps.html) and [Merge Regional Categorical Maps](Merge-Regional-Categorical-Maps.html) create the global map over the extent of the shape, moved outwards to the cells of the regional maps.
- [Get Region Info](Get-Region-Info.html) and [Get All Regions Info](Get-All-Regions-Info.html) give the regions in the default grid of the shape, defined by the Default Cell Width and Default Cell Height of [Load Shape](Load-Shape.html). Without it, they report an error. When the cell size of the default grid differs from the cell size of a map, their results differ from the regional maps of that map; use the cell size of the maps as the default cell size.

## Internal Name

RegionManager

## Usage examples

See practical examples of this functor in [Lesson 14: Using "For Each Category" and "Region Manager" to work with the concept of region](../guidebook/Regions-With-For-Each-Category.html) of the Guidebook.

[^900]: Available in Dinamica EGO 9.0.0 and later versions. Version 9.0.0 is currently under development, and details may change before release.
{% endraw %}
