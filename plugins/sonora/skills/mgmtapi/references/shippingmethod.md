# ShippingMethod

Generated on 2026-12-15 from the Sonora Management API spec. Do not edit; regenerate with `node scripts/sync-api-spec.js`.

Paths are relative to the base URL the scripts already hold, so pass them to `--path` as written.

| Method | Path | Summary |
|---|---|---|
| POST | `Shipping/Method` | Create shipping method |
| DELETE | `Shipping/Method/{id}` | Delete shipping method |
| GET | `Shipping/Method/{id}` | Get shipping method |
| PUT | `Shipping/Method/{id}` | Update shipping method |
| GET | `Shipping/Method/List` | List shipping methods |

## POST Shipping/Method

Creates a shipping method with no rates. Checkout offers it once it has an active rate. The name must be unique among the account's methods, ignoring case. The API refuses the write while nShift Delivery Checkout is active on any active channel, because nShift then manages the shipping methods.

Body: `Shipping.Models.Write.ShippingMethod`

Returns: `Envelope-Shipping.Models.Read.ShippingMethod`

## DELETE Shipping/Method/{id}

Deletes a shipping method with its rates and its texts. The API refuses to delete method 1, and a method that orders or integration mappings point at. Set `Active` to false on the method's rates instead, so checkout stops offering it. The API refuses the delete while nShift Delivery Checkout is active on any active channel, because nShift then manages the shipping methods.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| id | path | integer (int32) | yes | The id of the shipping method to delete. |

Returns: `BaseEnvelope`

## GET Shipping/Method/{id}

Gets a shipping method by id, with its rates, inactive rates included.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| id | path | integer (int32) | yes | The id of the shipping method to get. |

Returns: `Envelope-Shipping.Models.Read.ShippingMethod`

## PUT Shipping/Method/{id}

Replaces the whole shipping method. A property left out is cleared, or fails validation when it is required. Send back what a GET returned and change only what should change. The rates stay as they are. They are written through the rate routes. The main language's title is also the method's name on orders and in order mails, so a new title renames the method on past orders too. The API refuses to rename a method that nShift Delivery Checkout created, because nShift finds its methods by name. The API refuses the write while nShift Delivery Checkout is active on any active channel, because nShift then manages the shipping methods.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| id | path | integer (int32) | yes | The id of the shipping method to update. |

Body: `Shipping.Models.Write.ShippingMethod`

Returns: `Envelope-Shipping.Models.Read.ShippingMethod`

## GET Shipping/Method/List

Lists every shipping method of the account, each with its rates, inactive rates included.

Returns: `Envelope-List-Shipping.Models.Read.ShippingMethod`

## Schemas

### Shipping.Models.Write.ShippingMethod

A shipping method. The rate routes write its rates.

| Field | Type | Required | Description |
|---|---|---|---|
| Name | string |  | Required. The name of the method, at most 50 characters from the Windows-1252 character set. The name must be unique among the account's methods, and the comparison ignores case. Checkout shows it to shoppers as the option's name, and payment captures send it. |
| Titles | Shared.Models.LocalizableContent[] |  | The title per language, at most 200 characters each. The main language's title is also the method's name on orders and in order mails, past orders included. Orders store that name in the Windows-1252 character set, so they lose any other character. |
| Subtitles | Shared.Models.LocalizableContent[] |  | The subtitle per language, at most 300 characters each. |
| Descriptions | Shared.Models.LocalizableContent[] |  | The description per language. |
| DeliveryType | enum(Home, PickupStore, PickupPoint) |  | How the method delivers: `Home`, `PickupStore` or `PickupPoint`, or null. |
| Icon | string |  | The icon of the method, at most 50 characters from the Windows-1252 character set, or null. |
| TrackingUrl | string |  | The tracking URL of the method, at most 200 characters from the Windows-1252 character set, or null. |

### Envelope-Shipping.Models.Read.ShippingMethod

An envelope for the result and resource returned from an action.

| Field | Type | Required | Description |
|---|---|---|---|
| Resource | Shipping.Models.Read.ShippingMethod |  |  |
| Message | string |  | A status message for the action taken. |
| Details | string[] |  | Any validation messages for the data on the current action. |

### BaseEnvelope

A base envelope for the result of an action.

| Field | Type | Required | Description |
|---|---|---|---|
| Message | string |  | A status message for the action taken. |
| Details | string[] |  | Any validation messages for the data on the current action. |

### Envelope-List-Shipping.Models.Read.ShippingMethod

An envelope for the result and resource returned from an action.

| Field | Type | Required | Description |
|---|---|---|---|
| Resource | Shipping.Models.Read.ShippingMethod[] |  | The resource on which the action was taken. |
| Message | string |  | A status message for the action taken. |
| Details | string[] |  | Any validation messages for the data on the current action. |

### Shared.Models.LocalizableContent

A piece of localized content.

| Field | Type | Required | Description |
|---|---|---|---|
| LanguageCode | string |  | The 2-letter ISO 639-1 language code for this locale. |
| Content | string |  | The localized content. |

### Shipping.Models.Read.ShippingMethod

A shipping method, with the rates that set its price and say when checkout offers it.

| Field | Type | Required | Description |
|---|---|---|---|
| Id | integer (int32) |  | The id of the shipping method. |
| Name | string |  | The name of the method, unique among the account's methods without regard to case. Checkout shows it to shoppers as the option's name, and payment captures send it. |
| Titles | Shared.Models.LocalizableContent[] |  | The title per language. The main language's title is also the method's name on orders and in order mails, past orders included. |
| Subtitles | Shared.Models.LocalizableContent[] |  | The subtitle per language. |
| Descriptions | Shared.Models.LocalizableContent[] |  | The description per language. |
| DeliveryType | enum(Home, PickupStore, PickupPoint) |  | How the method delivers: `Home`, `PickupStore` or `PickupPoint`, or null when it isn't set. |
| Icon | string |  | The icon of the method, or null. |
| TrackingUrl | string |  | The tracking URL of the method, or null. |
| Rates | Shipping.Models.Read.ShippingRate[] |  | The rates of the method, inactive ones included. Checkout offers the first active rate that matches the cart, by sort order. |

### Shipping.Models.Read.ShippingRate

A price for a shipping method, and the carts it applies to.

| Field | Type | Required | Description |
|---|---|---|---|
| Id | integer (int32) |  | The id of the rate. |
| MethodId | integer (int32) |  | The id of the shipping method the rate belongs to. |
| Active | boolean |  | Whether checkout offers the rate. |
| ChannelId | integer (int32) |  | The channel the rate applies to, or null for all channels. |
| Country | string |  | The country code the rate applies to, such as `SE`, or null for all countries. |
| Currency | string |  | The currency code of the fees, such as `SEK`. |
| Fee | number (double) |  | The fee, including VAT at the VAT rate of the order's items. |
| ReturnFee | number (double) |  | The return fee. |
| Conditions | Shipping.Models.Read.ShippingRateConditions |  |  |
| FreightClassId | integer (int32) |  | The freight class of the rate. Checkout offers the rate only to a cart of exactly this class. |
| CustomerTypes | enum(Person, Organization)[] |  | The customer types the rate is limited to, `Person` or `Organization`. Empty means every customer. |
| CustomerGroupIds | integer (int32)[] |  | The customer groups the rate is limited to. Empty means every customer. |
| SortOrder | integer (int32) |  | The sort order. Checkout offers the first matching rate of each method. |
| Titles | Shared.Models.LocalizableContent[] |  | Titles that replace the method's title for this rate, per language. |
| Subtitles | Shared.Models.LocalizableContent[] |  | Subtitles that replace the method's subtitle for this rate, per language. |
| Descriptions | Shared.Models.LocalizableContent[] |  | Descriptions that replace the method's description for this rate, per language. |

### Shipping.Models.Read.ShippingRateConditions

The order values and weights a shipping rate applies to. Null means no limit.

| Field | Type | Required | Description |
|---|---|---|---|
| MinOrderValue | number (double) |  | The lowest order value the rate applies to, or null. |
| MaxOrderValue | number (double) |  | The highest order value the rate applies to, or null. |
| MinWeight | integer (int32) |  | The lowest cart weight the rate applies to, in the unit product weights use, or null. |
| MaxWeight | integer (int32) |  | The highest cart weight the rate applies to, in the unit product weights use, or null. |

