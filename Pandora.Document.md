## `@constructor` Pandora.Document
Defines Pandora's working area
#### `@namespace` : Pandora 
#### `@class` : Document
#### `@parameters` :

Name | Type | Description
--- | --- | --- |
Config | Object | Document configuration

***

#### `@properties` : 

- `config`

Name | Type |  Value | Description
--- | --- | --- | --- |
<b>source</b> | <i>String / HTMLImageElement</i> | `url`, `<img>` | Document background image
<b>destID</b> <i>(optional)</i> | <i>HTMLCanvasElement</i> |  | Canvas output
<b>width</b> <i>(optional)</i> | <i>Number</i> |  | Document width
<b>height</b> <i>(optional)</i> | <i>Number</i> |  | Document height
<b>format</b> <i>(optional)</i> | <i>String</i> | `jpeg`, `png` | Format of document's output when exported 
<b>quality</b> <i>(optional)</i> | <i>Number</i> | `0` to `1` | Quality of document's output when exported

- [`adjustments`](https://github.com/Marcotrombino/Pandora2/wiki/Document.adjustments)
- [`filters`](https://github.com/Marcotrombino/Pandora2/wiki/Document.filters)
- [`presets`](https://github.com/Marcotrombino/Pandora2/wiki/Document.presets)

#### `@methods` : 
- `export()`
- [`adjust(adjustment, params)`](https://github.com/Marcotrombino/Pandora2/wiki/Document.adjust)
- [`filter(adjustment, params)`](https://github.com/Marcotrombino/Pandora2/wiki/Document.filter)
- [`fill(params)`](https://github.com/Marcotrombino/Pandora2/wiki/Document.fill)
- [`blur(ratio)`](https://github.com/Marcotrombino/Pandora2/wiki/Document.blur)
- [`preset(preset)`](https://github.com/Marcotrombino/Pandora2/wiki/Document.preset)
