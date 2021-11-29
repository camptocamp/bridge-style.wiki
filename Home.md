# New features (as of December 2021)
## Conversion from ArcGIS Pro (.lyrx) to SLD
### General
* Add support for HSV colors (https://github.com/camptocamp/bridge-style/pull/4/commits/1a8f27834fa32eaf5df61dde5c0b548bfcc94f03)
* Add support for grescale (CIMGrayColor) (https://github.com/camptocamp/bridge-style/pull/15/commits/6a76520d7b2f8b1ecef5d2db55a3819f417053e5)
* Fix rule order so that elements are drawn in the correct order (https://github.com/camptocamp/bridge-style/pull/7)
### Symbols and polygons
* Add mapping for ESRI font markers (https://github.com/camptocamp/bridge-style/pull/4/commits/b570abec79399b839f1d29976025daab3bd72f99 and https://github.com/camptocamp/bridge-style/pull/6/)
* Improve support of polygon outlines (CIMPolygonSymbol) (https://github.com/camptocamp/bridge-style/pull/8)
* Fix symbol rotation angle (https://github.com/camptocamp/bridge-style/pull/9)
* Improve support for CIMCharacterMarker symbols (fill color and opacity, stroke opacity and width) (https://github.com/camptocamp/bridge-style/pull/10 and https://github.com/camptocamp/bridge-style/pull/13)
* Add support for no fill symbols (https://github.com/camptocamp/bridge-style/pull/15/commits/c9038d2545b6f9dfb5b824db053443a6bdbc38bc)
* Fix hatch polygon fill (CIMHatchFill) (https://github.com/camptocamp/bridge-style/pull/4/commits/a282ecda5cf8ff8d9a3291b9562d795d7b9258b5)
* Add partial support for CIMVectorMarker (circles) (https://github.com/camptocamp/bridge-style/pull/15/commits/dfe09a9fd15542e66283d374ba695f2c473341b8)
### Expressions
* Add support for Python syntax in expressions (https://github.com/camptocamp/bridge-style/pull/11)
* Add support for `WHERE` clause (https://github.com/camptocamp/bridge-style/pull/11)
* Add support for null value comparison in expressions (https://github.com/camptocamp/bridge-style/pull/14)
### Labels
* Add support for `WHERE` clause in labels (https://github.com/camptocamp/bridge-style/pull/11)
* Fix group vendor option (https://github.com/camptocamp/bridge-style/pull/15/commits/063b47b23f67b11423379c814793721475cf9cab)

## Other features
* Be able to use `bridge-style` as Python module (https://github.com/camptocamp/bridge-style/pull/1)
* Add library version (https://github.com/camptocamp/bridge-style/pull/4/commits/ae558e12f4212ea5bd0b8d02df79a97da214d423)
* Add version to SLD output (https://github.com/camptocamp/bridge-style/pull/4/commits/b4df9a43fc79369763a10112121ae3d1b8b839c5)

