# FreightClass

Generated on 2026-12-15 from the Sonora Management API spec. Do not edit; regenerate with `node scripts/sync-api-spec.js`.

Paths are relative to the base URL the scripts already hold, so pass them to `--path` as written.

| Method | Path | Summary |
|---|---|---|
| POST | `Shipping/FreightClass` | Create freight class |
| DELETE | `Shipping/FreightClass/{id}` | Delete freight class |
| GET | `Shipping/FreightClass/{id}` | Get freight class |
| PUT | `Shipping/FreightClass/{id}` | Update freight class |
| GET | `Shipping/FreightClass/List` | List freight classes |

## POST Shipping/FreightClass

Creates a freight class. The name must be unique among the account's classes, ignoring case.

Body: `Shipping.Models.Write.FreightClass`

Returns: `Envelope-Shipping.Models.Read.FreightClass`

## DELETE Shipping/FreightClass/{id}

Deletes a freight class. The API refuses to delete class 1, the last active `Normal` class, and a class that products or shipping rates use. A deleted product or an inactive rate counts as a use. Set `Active` to false instead to stop using a class.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| id | path | integer (int32) | yes | The id of the freight class to delete. |

Returns: `BaseEnvelope`

## GET Shipping/FreightClass/{id}

Gets a freight class by id, active or not.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| id | path | integer (int32) | yes | The id of the freight class to get. |

Returns: `Envelope-Shipping.Models.Read.FreightClass`

## PUT Shipping/FreightClass/{id}

Replaces the whole freight class. A property left out gets its default, or fails validation when it is required. The API refuses the change when another class has the name, or when the change would leave the account without an active `Normal` class. Deactivating a class that shipping rates use takes those rates out of checkout, because no cart gets an inactive class. A rename also changes the freight class name that nShift Delivery Checkout receives. An nShift rule that matches on the old name stops matching.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| id | path | integer (int32) | yes | The id of the freight class to update. |

Body: `Shipping.Models.Write.FreightClass`

Returns: `Envelope-Shipping.Models.Read.FreightClass`

## GET Shipping/FreightClass/List

Lists every freight class of the account, inactive ones included.

Returns: `Envelope-List-Shipping.Models.Read.FreightClass`

## Schemas

### Shipping.Models.Write.FreightClass

A freight class. Products and shipping rates each have one, and a rate applies only to a cart of its class.

| Field | Type | Required | Description |
|---|---|---|---|
| Name | string |  | Required. The name of the freight class, at most 300 characters. The name must be unique among the account's classes, and the comparison ignores case. |
| Type | enum(Normal, All, Any) |  | Required. `Normal`, `All` or `Any`. Checkout works out one class per cart from the active classes of its products. When all the products have the same class, the cart gets that class, whatever its type. Otherwise an `Any` class wins, as for a bulky product. When every class in the cart is `All`, as for free products, an `All` class wins. Any other mix gets an active `Normal` class, so the account must keep at least one. Among several `Any` or `All` classes, the lowest sort order wins. |
| Active | boolean |  | Required. Whether the class is active. Checkout leaves an inactive class out when it works out a cart's class. |
| SortOrder | integer (int32) |  | The sort order. Defaults to 0. Among several `Any` or `All` classes in one cart, the lowest sort order wins. |

### Envelope-Shipping.Models.Read.FreightClass

An envelope for the result and resource returned from an action.

| Field | Type | Required | Description |
|---|---|---|---|
| Resource | Shipping.Models.Read.FreightClass |  |  |
| Message | string |  | A status message for the action taken. |
| Details | string[] |  | Any validation messages for the data on the current action. |

### BaseEnvelope

A base envelope for the result of an action.

| Field | Type | Required | Description |
|---|---|---|---|
| Message | string |  | A status message for the action taken. |
| Details | string[] |  | Any validation messages for the data on the current action. |

### Envelope-List-Shipping.Models.Read.FreightClass

An envelope for the result and resource returned from an action.

| Field | Type | Required | Description |
|---|---|---|---|
| Resource | Shipping.Models.Read.FreightClass[] |  | The resource on which the action was taken. |
| Message | string |  | A status message for the action taken. |
| Details | string[] |  | Any validation messages for the data on the current action. |

### Shipping.Models.Read.FreightClass

A freight class. Products and shipping rates each have one, and a rate applies only to a cart of its class.

| Field | Type | Required | Description |
|---|---|---|---|
| Id | integer (int32) |  | The id of the freight class. |
| Name | string |  | The name of the freight class. The name is unique among the account's classes, and the comparison ignores case. |
| Type | enum(Normal, All, Any) |  | The type of the class: `Normal`, `All` or `Any`. The type decides how the class takes part when checkout works out a cart's class. |
| Active | boolean |  | Whether the class is active. Checkout leaves an inactive class out when it works out a cart's class. |
| SortOrder | integer (int32) |  | The sort order. Among several `Any` or `All` classes in one cart, the lowest sort order wins. |

