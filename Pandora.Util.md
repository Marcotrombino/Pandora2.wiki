## `@property` Pandora.Util
Contains utility methods
#### `@namespace` : Pandora 
#### `@properties` :

* `@methods` : `gradients`<br>Return a gradient

Name | Type | Value | Description
--- | --- | --- | ---
ctx | CanvasRenderingContext2D |  | Canvas context
gradient | String | &#x1F537; gradient | Gradient name
width | Number | | Gradient width
height | Number | | Gradient height

&#x1F537; gradient : 
* `blackToWhite`
* `whiteToBlack`
* `pannacotta`
* `light-brick`
* `brick`
* `sprite`

***

* `@methods` : `luminance`<br>Return CIE luminance from RGB

Name | Type | Value | Description
--- | --- | --- | ---
R | Number | `0` to `255` | Red channel value
G | Number | `0` to `255` | Green channel value
B | Number | `0` to `255` | Blue channel value

* `@methods` : `toHSL`<br>Return HSL from RGB

Name | Type | Value | Description
--- | --- | --- | ---
R | Number | `0` to `255` | Red channel value
G | Number | `0` to `255` | Green channel value
B | Number | `0` to `255` | Blue channel value

* `@methods` : `toRGB`<br>Return RGB from HSL

Name | Type | Value | Description
--- | --- | --- | ---
H | Number | `0` to `360` | Hue channel value
S | Number | `0` to `100` | Saturation channel value
L | Number | `0` to `100` | Lightness channel value

* `@methods` : `RGBtoCMK`<br>Return CMYK from RGB

Name | Type | Value | Description
--- | --- | --- | ---
R | Number | `0` to `255` | Red channel value
G | Number | `0` to `255` | Green channel value
B | Number | `0` to `255` | Blue channel value

* `@methods` : `CMKtoRGB`<br>Return RGB from CMYK

Name | Type | Value | Description
--- | --- | --- | ---
C | Number | `0` to `100` | Cyan channel value
M | Number | `0` to `100` | Magenta channel value
Y | Number | `0` to `100` | Yellow channel value
K | Number | `0` to `100` | Key/Black channel value

* `@methods` : `convolute`<br>Return convolute data

Name | Type | Value | Description
--- | --- | --- | ---
data | Array | | Canvas data before being processed
weights | Array | | Weight values
offset | Number | | Offset value
opaque | Boolean | `true`/`false` | Key/Black channel value

* `@methods` : `changeContrast`

Name | Type | Value | Description
--- | --- | --- | ---
value | Number | `0` to `255` | Channel value
