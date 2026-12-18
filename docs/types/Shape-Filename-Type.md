---
title: "Shape Filename Type"
nav_order: 22
parent: "Type System"
grand_parent: "Core Concepts"
since: "9.0.0"
since_build: "9.0.0-devel-3"
development: true
---
{% include development_banner.html %}
{% raw %}
# Shape Filename Type

A Shape Filename is a filename referring to a file containing vector features, such as a shapefile (`.shp`), a GeoPackage (`.gpkg`) or a GeoJSON file, used to load a [Shape](Shape-Type.html) with [Load Shape](../functors/Load-Shape.html). Any vector format supported by the GDAL/OGR library is accepted. If no path is given, the file is located relative to the model script. The filename can also be a URL or an `s3://`, `mem://` or `vsi://` location, as in [Map Filename Type](Map-Filename-Type.html).

## GUI Editor

The shape filename editor presents a file browser for selecting the target file, or typing its path directly. The browser lists the common vector formats, and any other file can be selected with "All files".

## EGO Script

A Shape Filename constant is written in [EGO Script](../EGO-Script.html) the same way as a [String](String-Type.html) literal, enclosed in double quotes — see [Constants](../EGO-Script.html#constants) for the general filename validation rules:

```
"c:/data/municipalities.shp"
```

## Automatic Conversions

- **Converted from**: [String Type](String-Type.html) and [Generic Filename Type](Generic-Filename-Type.html).
- **Converted to**: [String Type](String-Type.html) and [Generic Filename Type](Generic-Filename-Type.html).

Any extension is accepted; only an empty filename is rejected.

See [Type System](../Type-System.html) for the complete conversion reference across all types.
{% endraw %}
