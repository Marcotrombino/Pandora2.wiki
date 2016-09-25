## `@property` Document.adjustments
Applies an adjustment layer
#### `@global object` : Document
#### `@properties` : `@methods`

Name | Type | Description
--- | --- | ---
data | Array | Canvas data before being processed |
&#x1F534; params | Array | adjustment parameters
**`@return`**: **{Array}** data : Canvas data after being processed |

***
#### `@properties`:

- **`@method`**: `brightness`

Name | Type | Value | Description
--- | --- | --- | ---
&#x1F534; value | Number | `-150` to `150` | Adjustment value

- **`@method`**: `contrast`

Name | Type | Value | Description
--- | --- | --- | ---
&#x1F534; value | Number | `-50` to `100` | Adjustment value

- **`@method`**: `exposure`

Name | Type | Value | Description
--- | --- | --- | ---
&#x1F534; value | Number | `-100` to `100` | Adjustment value

- **`@method`**: `colorBalance`

Name | Type | Value | Description
--- | --- | --- | ---
&#x1F534; R | Number | `-255` to `255` | Red channel adjustment value
&#x1F534; G | Number | `-255` to `255` | Green channel adjustment value
&#x1F534; B | Number | `-255` to `255` | Blue channel adjustment value

- **`@method`**: `threshold`

Name | Type | Value | Description
--- | --- | --- | ---
&#x1F534; value | Number | `0` to `255` | Adjustment value

- **`@method`**: `gamma`

Name | Type | Value | Description
--- | --- | --- | ---
&#x1F534; value | Number | `0` to `5` | Adjustment value

- **`@method`**: `vibrance`

Name | Type | Value | Description
--- | --- | --- | ---
&#x1F534; value | Number | `-100` to `100` | Adjustment value

- **`@method`**: `saturation`

Name | Type | Value | Description
--- | --- | --- | ---
&#x1F534; value | Number | `0` to `10` | Adjustment value

- **`@method`**: `hue`

Name | Type | Value | Description
--- | --- | --- | ---
&#x1F534; value | Number | `0` to `360` | Adjustment value
