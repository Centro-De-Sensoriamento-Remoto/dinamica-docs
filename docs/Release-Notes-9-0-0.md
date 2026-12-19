---
title: "Release Notes 9.0.0"
nav_exclude: true
---
{% raw %}
# Dinamica EGO 9.0.0

> **Development version.** Dinamica EGO 9.0.0 is currently under development. This list may change before release.

Changes compared to version [8.14.0](Release-Notes-8-14-0.html).

## 1. New features

### Image expressions

- **Local variables** - `let _a: EXPR, _b: EXPR in EXPR` declares local variables in image expressions. Each binding is evaluated once and can use the previous ones. See [Local Variables](Calculate-Functors.html#local-variables-let--in).
- **Neighborhood reduce** - `nbReduce(iX, INIT, REDUCE, h, w)` combines the cells of a window into a single value. The accumulator `_acc` starts with `INIT`, and `REDUCE` combines it with each cell of the window, available through `_elem`, `_eline`, `_ecolumn` and `_eindex`. It is available in Calculate Map, Calculate Categorical Map and Calculate Multiple Maps. See [Neighborhood Reduce Operator](Calculate-Functors.html#10-neighborhood-reduce-operator).
- **Null-preserving position access** - the new expression `iX[[line, col]]` returns the value of an image at the given position, like `iX[line, col]`, but returns null instead of 0 when the cell is null. See [Image Operators and Functions](Calculate-Functors.html).

### Calculate Multiple Maps

- New functor [Calculate Multiple Maps](functors/Calculate-Multiple-Maps.html), shorthand `#*`, which evaluates a struct expression and returns one map for each field in a [Struct](types/Struct-Type.html).
- New functor [Extract Struct Map](functors/Extract-Struct-Map.html), which retrieves a map from a Struct by name.
- **Creating hooks** - the graph action bar of Calculate Multiple Maps has the button that creates its Number Map, Number Table and Number Value functors, as in Calculate Map. A new Calculate Multiple Maps is created with a Number Map inside it.[^900-devel-3]

### Shapes in map calculators

- New functor [Load Shape](functors/Load-Shape.html), which loads vector features (a [Shape](types/Shape-Type.html)) from a shapefile or any other vector format supported by GDAL/OGR, such as GeoPackage and GeoJSON. Each feature gives its cells the value of a numeric attribute or a constant. Options define whether only the cell centers or all touched cells are covered and how the values of overlapping features are combined: last feature, sum, minimum or maximum. It accepts the same URLs, archives and Workdir locations as Load Map.[^900-devel-3]
- New hook [Number Shape](functors/Number-Shape.html), which uses a shape as an image in Calculate Map, Calculate Categorical Map and Calculate Multiple Maps. The shape is identified by `i1`, `i2`… as the maps, and every image operator accepts it, including the neighborhood functions. It is rasterized on demand in the grid defined by the maps of the calculation, block by block, producing the same cells as [Rasterize Shape](functors/Rasterize-Shape.html) on that grid, without saving a map to disk. The shape does not contribute to the extent of the calculation, and a calculation must have at least one map. When its projection differs from the projection of the maps, the shape is reprojected, once for each projection.[^900-devel-3]
- **Abbreviated syntax** - a shape is referenced as `#name`, as a map. Reading the script creates a Number Shape for the variables that hold shapes.[^900-devel-3]
- New type [Shape Filename](types/Shape-Filename-Type.html), used by Load Shape, with its carrier functor [Shape Filename](functors/Shape-Filename.html). The graph action bar of the map calculators has the button that creates a Number Shape, and the numbers of new Number Map and Number Shape functors are assigned from the same sequence.[^900-devel-3]
- [Extract Categorical Map Attributes](functors/Extract-Categorical-Map-Attributes.html) accepts a shape as the categories. The input, renamed from Categorical Map (`categoryMap`) to Categories (`categories`), has the new type [Categorical Map Or Shape](types/Categorical-Map-Or-Shape-Type.html); scripts using the previous name keep working. The shape is rasterized in the grid of the value map, without changing it, and reprojected when necessary. Its values must be 32-bit integers: values from real or 64-bit integer fields are accepted when they are integers within this range. Only the cells near the features of the shape are visited.[^900-devel-3]
- Dropping a vector file on the sketch offers to create a Load Shape or a Shape Filename functor.[^900-devel-3]

### Map files

- **Sparse GeoTIFF maps** - sparse maps saved as GeoTIFF (`.tif`) leave out of the file the blocks whose cells are all null, using the `SPARSE_OK` creation option of GDAL. The files are smaller, and the blocks left out are read as null cells by Dinamica EGO and by other software that reads GeoTIFF files with GDAL.

### Functor editor

- **Highlighting** - the expression editor highlights the `let` and `in` keywords, the local variables and the separators of `let`/`in` bindings, and the variables of `nbReduce()`.
- **Window size** - the functor editor window opens large enough to show its content without scroll bars whenever it fits on the screen.
- **Enlarging the window** - editors that benefit from more space, such as the editors of expressions, code, tables and lookup tables, now grow when the functor editor window is enlarged, sharing the additional height. Before, this only happened when the window had a single port.

### Console

- **Viewers ignored** - DinamicaConsole ignores the viewers of the model being run. Output ports marked for inspection in the interface no longer keep their data in memory during the execution, and they no longer prevent the copy optimization from reusing that data. The model written with the `--output` option does not include the viewers.

---

## 2. Performance

None of these changes affect results.

### Task scheduling

- **Task families** - the tasks created by each functor, and by each task of a loop that runs its steps simultaneously, form a task family. A worker without work prefers the tasks of the family that most workers are running, so workers tend to finish one part of the model before starting another, tasks that use the same data run close in time and fewer parts of the model keep data in memory at the same time. Families can be turned off with "Tools => Options \| Execution \| General \| Task Families \| Use task families" or the `-disable-task-families` option, and the families of loop tasks with "Start a family for each simultaneous loop step" or `-disable-loop-step-families`. The status bar shows both options as "Fam:", and clicking it opens them in the Options dialog. See [Task Families](Parallel-Execution.html#task-families).
- **Worker information** - the Workers tab of the Execution Monitor shows the number of tasks in each worker's queue and, for each worker running a task, the family of the last task with a family it ran, marking the oldest active family. The Workers tab of the DinamicaConsole `-profile` interface shows the last family of each worker. See [Monitoring Parallel Execution](Parallel-Execution.html#monitoring-parallel-execution).

### Calculators

- **Skipping cells with null results** - Calculate Map, Calculate Categorical Map and Calculate Multiple Maps no longer evaluate the expression in cells where a null input map guarantees a null result. This is the case of expressions such as `i1 * 2 + i2` or `if isNull(i1) then null else i2`, where a null cell in `i1` always makes the result null. The cell is written as null without evaluating the expression or reading the other maps. In Calculate Multiple Maps, the cell is skipped only when the null input makes every field of the struct null. The input maps used this way are listed in the debug log, under the `FUNCTOR_EXECUTION` subsystem. The calculation on accelerator devices does not use this optimization.
- **Calculating only the non-null cells of a sparse map** - when a sparse input map of Calculate Map, Calculate Categorical Map or Calculate Multiple Maps guarantees a null result wherever its cells are null, the expression is evaluated only at the non-null cells of that map, and every other cell of the result is null. If several input maps meet this condition, the one with the fewest non-null cells is used. The optimization applies when less than 1% of the cells of the map are non-null or when the map has less than 5000 cells. It also applies to sparse maps that are virtualized to match the format of the other input maps. In this case, the calculation runs on the processors. When the result is sparse, the non-null cells of that map are divided among multiple tasks. The map used is listed in the debug log, under the `FUNCTOR_EXECUTION` subsystem. See [Null-strict maps](Calculate-Functors.html#null-strict-maps).
- **Calculating only the stored blocks of a GeoTIFF map** - when the input map of Calculate Map, Calculate Categorical Map or Calculate Multiple Maps that guarantees a null result wherever its cells are null is a GeoTIFF (`.tif`) map kept on disk and read on demand, as with the storage mode Prefer Disk, and its file leaves out the blocks of null cells, as sparse maps saved with `SPARSE_OK` do, the expression is evaluated only at the cells of the blocks stored in the file. The optimization applies when these cells are less than 50% of the cells of the map. The cells are divided among multiple tasks also when the result is dense, in ranges that never share a page of the result between two tasks. With `resultSparsity = .auto`, the result is sparse when these cells are less than 1% of the cells of the map. See [Null-strict maps](Calculate-Functors.html#null-strict-maps).[^900-devel-3]
- **Dense results of sparse maps calculated in parallel** - when Calculate Map, Calculate Categorical Map or Calculate Multiple Maps calculate only the non-null cells of a sparse map, as described above, the cells are divided among multiple tasks also when the result is dense, including results kept on disk. Before, dense results were calculated by a single task.[^900-devel-3]
- **Extracting categorical attributes of GeoTIFF maps with blocks left out** - when the category map of [Extract Categorical Map Attributes](functors/Extract-Categorical-Map-Attributes.html) is a GeoTIFF (`.tif`) map kept on disk and read on demand whose file leaves out the blocks of null cells, only the blocks stored in the file are visited.[^900-devel-3]
- **Virtualized GeoTIFF maps with blocks left out** - the blocks left out of a GeoTIFF map read on demand are also skipped when the map is virtualized to match the format of the other maps, as when its resolution or extent differs. This applies to Calculate Map, Calculate Categorical Map, Calculate Multiple Maps and Extract Categorical Map Attributes, as described above.[^900-devel-3]
- **Result sparsity** - the `resultIsSparse` flag of Calculate Map, Calculate Categorical Map and Calculate Multiple Maps is replaced by the `resultSparsity` port, with the values `.dense`, `.sparse` and `.auto`. With `.auto`, the default, the result is sparse when only the non-null cells of a sparse map are calculated, as described above, and dense otherwise. Models created with earlier versions are converted automatically: `.no` becomes `.dense`, `.yes` becomes `.sparse`, and a model that does not set the flag uses `.dense`, because the flag defaulted to `.no`. When the flag is given by another functor, the model receives a calculation that converts it. See [Calculate Map](functors/Calculate-Map.html).
- **Filling sparse maps with null** - filling a sparse map with its null value no longer visits every cell of the map. Results of Calculate Map, Calculate Categorical Map and Calculate Multiple Maps created as sparse maps benefit from it when the optimization above is used.
- **Sparse results calculated in parallel** - Calculate Map, Calculate Categorical Map and Calculate Multiple Maps calculate sparse results using multiple tasks, as is already done for dense results. Each task keeps the non-null cells it calculates and stores them in the result in batches, every million cells visited, instead of the result being calculated by a single task. This applies to the calculation of every cell and to the calculation of only the non-null cells of a sparse map, described above.
- **Updating an input map in place** - Calculate Map and Calculate Categorical Map write the result over a map received by one of their Number Map functors, instead of allocating a new map, when every other functor that uses that map is certain to run before the calculator, because the calculator depends on those functors. The map must be kept in memory or be a temporary map, created by Dinamica EGO on disk. It must have a single layer and the cell type and null value of the result, and need no virtualization to match the format of the result. Sparse maps and maps read on demand from a file, as with the storage mode Prefer Disk, are not used this way. Neither are maps that the expression reads at cells other than the one being calculated, such as through neighborhood functions or `iX[line, col]`. The result must be dense and calculated over all cells, on the processors. Inside a loop, a map that comes from outside the loop is used only when it enters the loop through the initial port of a Mux. If several maps meet these conditions, the one with the lowest number is used. The result has the default layer names and no categorization, as an allocated result. A viewer attached to the port that produces the map receives a copy of it. The decision for each Number Map, and the reason when the map is not used, is listed in the debug log, under the `FUNCTOR_COPY_ANALYSIS` subsystem.
- **Lookup table calculators in parallel** - [Calculate Lookup Table Values](functors/Calculate-Lookup-Table-Values.html) and [Calculate Lookup Table Keys And Values](functors/Calculate-Lookup-Table-Keys-And-Values.html) can evaluate their expressions using multiple tasks, when the base lookup table is large enough for it. Each task calculates its own rows, and the results are added to the result lookup table in the order of the keys of the base lookup table, so a key calculated more than once keeps the last value, as before.[^900-devel-3]

### Copy optimization

- The copy optimization, which decides which functors copy the data they receive before changing it, was rewritten following the definition in "The Dinamica EGO Virtual Machine" (Ferreira, Soares-Filho and Pereira, Science of Computer Programming 173, 2019).
- The debug log lists, under the `FUNCTOR_COPY_ANALYSIS` subsystem, every input port that copies its data, the reason for the copy and the steps of the analysis that led to it.
- **Copying sparse maps** - copying a sparse map, such as a map loaded with the storage mode `.loadAsSparse` or a sparse result of a calculator, copies only its non-null cells instead of visiting every cell of the map. This applies to the copies made by the copy optimization and to the copies received by viewers.

### Loading maps

- **Loading sparse maps in parallel** - Load Map and Load Categorical Map with the storage mode `.loadAsSparse` now read the map using multiple tasks, as is already done for maps loaded in memory. Each task reads its part of the map and keeps only the non-null cells. Invalid real values (NaN and infinity) are read as null cells. The map is read by a single task when loading maps in parallel is disabled, for example with the `--disable-parallel-map-load` option of DinamicaConsole.
- **Loading maps in memory** - Load Map and Load Categorical Map read the cells of maps loaded in memory directly into the map, without an intermediate copy. This applies when the map is read by multiple tasks and by a single task.
- **Loading GeoTIFF maps stored in strips** - when Load Map and Load Categorical Map read a GeoTIFF (`.tif`) map stored in strips, in memory or with the storage mode `.loadAsSparse`, the map is read in whole strips, so that every strip is read only once. This applies when the map is read by multiple tasks and by a single task. The parts of the map whose strips are left out of the file, as in sparse maps saved with `SPARSE_OK`, are not read, and their cells are null.
- **Loading GeoTIFF maps stored in tiles** - when Load Map and Load Categorical Map read a GeoTIFF (`.tif`) map stored in tiles, in memory or with the storage mode `.loadAsSparse`, each tile is read and decoded only once. Maps in memory receive the cells of each tile directly. Tiles left out of the file are not read, as with strips, and their cells are null. With multiple tasks, the tiles that need to be read are divided among the tasks. This applies when the map is read by multiple tasks and by a single task.
- **Loading maps from compressed files** - Load Map and Load Categorical Map read maps stored in compressed files and archives (`.gz`, `.zip`, `.7z`, `.rar`, `.tar.gz` and `.tgz`), local or remote, using a single task. Reading them with multiple tasks made each task decompress the file from the beginning.
- **Loading remote maps again** - the data read from remote maps, given by URLs or S3 paths, is kept in a memory cache of up to 256 MB, so loading the same remote map again does not download it again. The size can be changed with the environment variable `CPL_VSIL_CURL_CACHE_SIZE`. See [GDAL Configuration Options](Environment-Variables.html#gdal-configuration-options).

### Maps kept on disk

- **GeoTIFF maps stored in tiles kept on disk** - when a GeoTIFF (`.tif`) map stored in tiles is kept on disk and read on demand, as with the storage mode Prefer Disk, each tile is read and decoded only once while it is in use. Tiles left out of the file, as in sparse maps saved with `SPARSE_OK`, are not read, and their cells are null. Reading a tiled map line by line, or by tasks that split the map in sections of lines, no longer decodes the same tiles again for each line. This applies to maps opened only for reading.
- **Maps stored in strips kept on disk** - when a map stored in strips, as most GeoTIFF (`.tif`) maps are, is kept on disk and read on demand, as with the storage mode Prefer Disk, its cells are kept in memory in groups of whole strips, and each strip is read whole, instead of in parts of 4 Kbytes. Strips left out of the file are not read and take no space in memory, as with tiles, and their cells are null. This applies to maps opened only for reading whose strips have at most 256 Kbytes.
- **Small maps kept on disk** - maps kept on disk and read on demand, as with the storage mode Prefer Disk, that have less than 2 Mbytes now keep in memory between 1/4 and 1/2 of their cells, as temporary maps already did. Maps with less than 64 Kbytes are still kept entirely in memory. This does not apply to the GeoTIFF maps stored in tiles described above, and maps stored in strips keep at least 8 groups of strips in memory.
- **Memory allocated on first use** - maps kept on disk and read on demand, as with the storage mode Prefer Disk, and the temporary maps created by Dinamica EGO on disk allocate the memory for each part of the map kept in memory only when that part is first read. A map read only in part, such as through a small window, uses only the memory of the parts read. The memory listed for these maps in the resource utilization of the interface and in the Resources tab of DinamicaConsole is the memory actually allocated, including the structures used to find the parts kept in memory, and grows as the map is read. Before, that memory was allocated, and listed, in full when the map was opened.

### Extracting attributes and saving

- **Extracting attributes of sparse maps** - [Extract Map Attributes](functors/Extract-Map-Attributes.html) visits only the non-null cells of sparse maps, such as maps loaded with the storage mode `.loadAsSparse`, when calculating the dynamic and statistical attributes.
- **Extracting attributes of GeoTIFF maps with blocks left out** - when the map of [Extract Map Attributes](functors/Extract-Map-Attributes.html) is a GeoTIFF (`.tif`) map kept on disk and read on demand, as with the storage mode Prefer Disk, whose file leaves out the blocks of null cells, only the blocks stored in the file are visited, and the cells of the other blocks are counted as null cells.[^900-devel-3]
- **Extracting categorical attributes with sparse category maps** - when the category map of [Extract Categorical Map Attributes](functors/Extract-Categorical-Map-Attributes.html) is a sparse map, such as a map loaded with the storage mode `.loadAsSparse`, only its non-null cells are visited, since the cells whose category is null are ignored.
- **Extracting categorical attributes with many categories** - [Extract Categorical Map Attributes](functors/Extract-Categorical-Map-Attributes.html) is much faster when the category map has many categories. The dynamic and statistical attributes are calculated in a single pass over the map, the attributes of each category are kept together, and the rows of the result are added to the table in key order instead of being built as sub-tables and merged. With 4 million categories, it runs more than 6 times faster.
- **Extracting categorical attributes in parallel** - [Extract Categorical Map Attributes](functors/Extract-Categorical-Map-Attributes.html) splits the categories among the tasks to merge the attributes found in each part of the map, calculate the statistical attributes, sort the categories, collect the values of the attributes and release them. Before, these steps ran on a single task. When the statistical attributes are not extracted, each category uses less than a third of the memory it used before, which reduces the memory needed by maps with many categories.[^900-devel-3]
- **Saving maps** - [Save Map](functors/Save-Map.html) writes the cells to the file in blocks of lines instead of one line at a time, in every format except ASCII (`.asc`). Maps kept in memory are written directly from their cells, without an intermediate copy. Sparse maps are written by visiting only their non-null cells, instead of looking up each cell of the map. GeoTIFF (`.tif`) maps with a single layer are written to the file one whole strip at a time, without an intermediate copy.
- **Compressing GeoTIFF maps** - compressed GeoTIFF (`.tif`) maps are saved in strips of up to 256 Kbytes per layer instead of the default strips of GDAL, which usually hold a single line, so the cells are compressed faster. The cells are compressed in parallel only by the workers that are idle when the map is saved. When all workers are busy, the task that saves the map compresses the cells by itself, so saving maps no longer slows down the other tasks of the execution.[^900-devel-3]

### Tables

- **Building and freeing tables** - tables use less memory and are built, copied and freed faster. The index used to find the rows of a table by their keys stores only the position of each row instead of a copy of its keys, and the columns of tables with few rows no longer reserve space for 2048 values. Models that create many small tables, such as sub-tables, benefit the most.
- **Sub-tables** - [Set Table By Key](functors/Set-Table-By-Key.html) and [Get Table From Key](functors/Get-Table-From-Key.html) look only at the rows whose keys start with the given keys, instead of visiting every row of the table.
- **Adding key columns** - adding a key column to a table, as done by [Add Table Column](functors/Add-Table-Column.html), no longer rebuilds the index of the table.
- **Merging sub-tables** - tables built from many sub-tables, as with [Set Table By Key](functors/Set-Table-By-Key.html), merge them much faster. The rows of each sub-table are added to the index of the table in key order, at a constant cost per row.
- **Finding rows by their keys** - finding a row by its keys, as done by [Get Table Value](functors/Get-Table-Value.html) and by the table references of the calculators, is faster in tables with many rows, especially when the keys are strings.
- **Replacing sub-tables** - when [Set Table By Key](functors/Set-Table-By-Key.html) replaces a sub-table with many rows, the rows are removed with a single pass over the index of the table, instead of searching the index for each row.
- **Combining sub-tables** - [Set Table By Key](functors/Set-Table-By-Key.html) with Combine Sub Tables set visits the rows of the sub-table and of the table together, in key order, instead of searching the table for each row of the sub-table. Combining a sub-table with 2 million rows is more than 10 times faster.
- **Getting sub-tables** - [Get Table From Key](functors/Get-Table-From-Key.html) copies the rows of the result in blocks of consecutive rows and builds the index of the result without comparing keys.
- **Faster table output in parallel functors** - [Get Elevation Graph Tops And Bases](functors/Get-Elevation-Graph-Tops-And-Bases.html), [Get Elevation Graph Info](functors/Get-Elevation-Graph-Info.html), [Get Elevation Graph Common Paths Summaries](functors/Get-Elevation-Graph-Common-Paths-Summaries.html), [Find Elevation Graph Bases](functors/Find-Elevation-Graph-Bases.html), [Find Elevation Graph Paths](functors/Find-Elevation-Graph-Paths.html), [Find Nearest 2D Points From Spatial Index](functors/Find-Nearest-2d-Points-From-Spatial-Index.html) and [Extract Map Values](functors/Extract-Map-Values.html) are faster when they run with multiple tasks. Each task adds its rows to the result tables at once, in key order, instead of one row at a time.

### Categories

- **Consecutive categories** - categories without names or colors of their own, such as the categories determined automatically from the values of a map, are stored as ranges of consecutive values instead of one value at a time. When the category values are mostly consecutive, the categories use less memory and checking whether a value is a category, as done for each cell by [Calc Areas](functors/Calc-Areas.html) and [Calc Neighborhood](functors/Calc-Neighborhood.html), is faster.
- **For Each Category** - when running for several categories simultaneously, [For Each Category](functors/For-Each-Category.html) no longer searches for each category starting from the first one. The time spent finding the categories grew with the square of the number of categories and reached several seconds with 100,000 categories.
- **Removing categories that do not occur in the map** - [Load Categorical Map](functors/Load-Categorical-Map.html) with Recreate Categories set and [Assign Map Categories](functors/Assign-Map-Categories.html) without given categories remove the categories that do not occur in the map without searching for each category by its position, which also took time that grew with the square of the number of categories.
- **Category values** - [For Each Category](functors/For-Each-Category.html) running one category at a time, [Calc Areas](functors/Calc-Areas.html), [Calc Neighborhood](functors/Calc-Neighborhood.html), [Calc Reciprocal Similarity Map](functors/Calc-Reciprocal-Similarity-Map.html) and [Determine Weights Of Evidence Ranges](functors/Determine-Weights-Of-Evidence-Ranges.html) no longer generate the name and the color of each category when only the category values are used. This mostly speeds up maps with many categories.[^900-devel-3]

### Regions

- **Region masks created on demand** - [Region Manager](functors/Region-Manager.html) and [For Each Region](functors/For-Each-Region.html) no longer create the masks of all regions in advance when the region map has more than 100,000 regions, or when the bounds of the regions, including the border, add up to more cells than the region map has. The mask of a region is created when a functor uses it, such as [Regionalize Map](functors/Regionalize-Map.html), [Get Region Info](functors/Get-Region-Info.html) or [Merge Regional Maps](functors/Merge-Regional-Maps.html), and is not kept. Region maps with millions of regions, such as maps that identify each patch, no longer spend hours and large amounts of memory creating the masks of every region before the regions are used. In these cases, the region manager keeps the region map while it exists, and the mask of a region is created again each time a functor uses it, so a model that regionalizes several maps for each region creates it several times. With fewer regions whose bounds do not overlap that much, the masks are still created in advance. See the notes of [Region Manager](functors/Region-Manager.html#notes).[^900-devel-3]
- **Get All Regions Info** - [Get All Regions Info](functors/Get-All-Regions-Info.html) calculates the bounds of the regions without creating their masks, using multiple tasks, and adds the rows to the table in key order, in batches.[^900-devel-3]
- **Region bounds read in blocks** - [Region Manager](functors/Region-Manager.html) and [For Each Region](functors/For-Each-Region.html) read the region map one line at a time to find the bounds of the regions. Each run of consecutive cells with the same value is handled once, instead of looking up the region of every cell.[^900-devel-3]
- **Sparse region maps** - when the region map is a sparse map, such as a map loaded with the storage mode `.loadAsSparse`, only its non-null cells are visited to find the bounds of the regions.[^900-devel-3]
- **GeoTIFF region maps with blocks left out** - when the region map of [Region Manager](functors/Region-Manager.html) or [For Each Region](functors/For-Each-Region.html) is a GeoTIFF (`.tif`) map kept on disk and read on demand, as with the storage mode Prefer Disk, whose file leaves out the blocks of null cells, only the blocks stored in the file are read to find the bounds of the regions, when the null value is not a region.[^900-devel-3]
- **Regions with many categories** - creating the region manager no longer generates the name and the color of every category, and no longer goes through every category of the region map. The time depends on the regions that occur in the map, not on the categories. A region map with 20 million categories spent 49 s only on this step before.[^900-devel-3]

### Elevation graphs

- **Creating elevation graphs** - [Create Elevation Graph](functors/Create-Elevation-Graph.html) creates the nodes of the graph using multiple tasks, reading the properties of each patch directly from Properties instead of searching the table for each patch. The nodes are stored together in memory, so the functors that visit every node of an elevation graph, such as [Get Elevation Graph Info](functors/Get-Elevation-Graph-Info.html), start each task directly at its part of the graph.[^900-devel-3]
- **Filtering elevation graphs** - [Filter Elevation Graph](functors/Filter-Elevation-Graph.html) transfers the parent and child nodes of the removed patches to the kept patches and calculates their combined areas using multiple tasks. A removed patch reached through several paths is visited only once for each kept patch. The kept patches are found by visiting the keys of Filtered Patches instead of searching it for each patch of the graph. When every patch of the graph is kept, the graph is returned as it is, without being copied. The functor now reports its progress.[^900-devel-3]

---

## 3. Changes

- **GeoTIFF compression** - compressed GeoTIFF (`.tif`) maps are now saved with DEFLATE instead of LZW. [Rasterize Shape](functors/Rasterize-Shape.html) and [Transform Map](functors/Transform-Map.html) also use DEFLATE to compress their GeoTIFF output maps.[^900-devel-3]
- **ER Mapper maps with extra data** - ER Mapper (`.ers`) maps whose data file is larger than the header describes are now rejected when the map is opened, however they are loaded, including when kept on disk and read on demand.
- Removed the Twitter entry from the Help menu.
- **Workers reported by agents** - an agent started with the `-processors` option reports that number of workers to the coordinator as `numCpus`, the value read by the Requirement Expression of [Run Remotely](functors/Run-Remotely.html). Before, it reported the number of processor cores detected on its machine, even when it ran jobs with a different number of workers. See [Choosing Agents with Requirements](Remote-Execution.html#choosing-agents-with-requirements).
- The expression editor opens showing the beginning of the expression.
- **Removing key columns** - removing a key column from a table now fails and leaves the table unchanged when the remaining key columns would contain duplicated keys. Before, the rows with duplicated keys were kept in the table but could no longer be found by their keys.
- **Order of the regions in For Each Region** - [For Each Region](functors/For-Each-Region.html) may process the regions in a different order than in earlier versions. The order was never defined, but a model whose steps depend on each other, for example through a Mux, may give different results.[^900-devel-3]
- **Nodes of elevation graphs** - [Create Elevation Graph](functors/Create-Elevation-Graph.html) creates a node for every patch listed in Properties. A patch without neighbors in Neighborhood Table becomes a node without parent or child nodes, so it is both a top and a base. Before, only the patches listed in Neighborhood Table became nodes. Patch ids in Properties that are not whole numbers are now reported as errors.[^900-devel-3]

---

## 4. Bug fixes

### Image expressions

- Fixed the GPU implementation of `iX[line, col]`, which returned null instead of 0 for a null cell. It now behaves like the CPU implementation.
- Fixed expressions that combine `iX[line, col]` with elements not supported on accelerator devices, such as `nbMinRef(...) + i1[line, column]`. Depending on the order of the elements, these expressions were marked as compatible with accelerator devices and sent to them. They now run on the processors.
- Fixed the neighborhood functions in image expressions compiled to native code, which read the cells of the window as 32-bit real numbers. In maps of 64-bit real numbers, the values of the window lost precision.

### Interface

- Opening the documentation of a functor from the graph action bar no longer hides the navigation panel of the documentation website.
- Fixed importing a submodel into a model that contains a hollow functor.
- Fixed the error shown when opening the functor editor of a new Number Map, or another functor that identifies its input by a number, placed directly in the script instead of inside a container.[^900-devel-3]
- Functor and submodel tooltips break their lines at the real width of the text, so lines are no longer broken too early or too wide.
- **Linux** - fixed the graph action bar, which could disappear or lose its transparency. OpenGL rendering is no longer forced, avoiding display problems on newer Linux systems.
- **Identifiers shown with names and icons** - fixed several problems in expressions whose identifiers are shown with their names and icons. Long lines could extend past the right edge of the editor and hide part of the expression, the expression could be displayed incorrectly, the arrow keys could move the cursor to the wrong place, double-clicking an identifier did not always select it, and undo could stop working or restore the wrong text. Typing in long expressions is also faster.
- **Resizing** - port descriptions and messages are no longer displayed with wrong line breaks or cut off after resizing or scrolling the window, and the editors no longer flicker while the window is resized.
- **Resource utilization** - the maps, tables and lookup tables received through functors such as Number Map and Number Table are listed as used by the functor that contains them until it ends, also while the calculation runs. Before, they were not listed after the container received them. This applies to every functor that contains such functors, such as the calculators, Calculate Python Expression, Calculate R Expression, the select functors and the Weights of Evidence functors. The maps and tables that these functors create are listed as used by them from the moment they are created, instead of by the last functor they contain, and a map that Calculate Map or Calculate Categorical Map updates in place is listed as its result from the moment it is chosen. The same applies to the Resources tab of DinamicaConsole.

### Maps kept on disk

- Maps kept on disk and read on demand, as with the storage mode Prefer Disk, no longer expose the invalid values (NaN and infinite) of real map files. These cells are read as null cells, as in maps loaded in memory. Before, the functors that read the cells in blocks, such as [Save Map](functors/Save-Map.html) and the calculators that run on accelerator devices, received the invalid values. The cells written in blocks to these maps also have their invalid values replaced by the null value.[^900-devel-3]

### Tables

- Fixed [Get Table From Key](functors/Get-Table-From-Key.html), which compared only the last of the given keys. Given the keys `[1, 5]`, it also returned the rows whose keys start with `[2, 5]`.
- Fixed [Set Table By Key](functors/Set-Table-By-Key.html), which could fail or keep rows that should have been replaced when one of the replaced rows was the last row of the table.
- Fixed table columns whose number of rows became a multiple of 2048 when resized, as when adding a column to a table or merging sub-tables. The last 2048 rows of the column could get wrong values, and rows added afterwards could overwrite existing ones.
- Fixed removing a key column from a table with sub-tables that had not been merged yet, which could fail or leave the table invalid.
- Fixed [Set Table By Key](functors/Set-Table-By-Key.html) replacing a sub-table while other sub-tables with related keys had not been merged into the table yet. It could keep rows that should have been replaced or fail because of duplicated keys.
- Fixed [Get Table From Key](functors/Get-Table-From-Key.html), which did not find the rows of a sub-table inserted under fewer keys that had not been merged into the table yet.
- Fixed a crash when reading a CSV lookup table larger than 2 GB that contains an error, as when such a file is dropped onto a model. The application crashed while building the error message, instead of reporting the error.[^900-devel-3]

### Extracting attributes

- Fixed [Extract Categorical Map Attributes](functors/Extract-Categorical-Map-Attributes.html) with maps of more than one layer. The layers are processed at the same time, and they could update the attributes of the same category simultaneously, producing wrong attributes or a failure.[^900-devel-3]

### Categories

- Fixed the comparison of the categories of two maps when only the categories of one of them had names or colors assigned. Maps with the same categories, names and colors were considered different, and maps that differed only by additional categories with larger values were considered equal. This comparison is used, for example, when layers are added to a multi-layer map.

[^900-devel-3]: Available in Dinamica EGO 9.0.0-devel-3 and later versions.

{% endraw %}
