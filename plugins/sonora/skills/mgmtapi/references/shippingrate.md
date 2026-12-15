# ShippingRate

Generated on 2026-12-15 from the Sonora Management API spec. Do not edit; regenerate with `node scripts/sync-api-spec.js`.

Paths are relative to the base URL the scripts already hold, so pass them to `--path` as written.

| Method | Path | Summary |
|---|---|---|
| POST | `Shipping/Method/{methodId}/Rate` | Create shipping rate |
| DELETE | `Shipping/Rate/{id}` | Delete shipping rate |
| GET | `Shipping/Rate/{id}` | Get shipping rate |
| PUT | `Shipping/Rate/{id}` | Update shipping rate |

## POST Shipping/Method/{methodId}/Rate

Adds a rate to a shipping method. For each method, checkout takes the first active rate by sort order whose conditions match the cart, and offers the method at that rate's fee. A rate with no channel and no country shows in the checkout of every market that has its currency. The API refuses the write while nShift Delivery Checkout is active on any active channel, because nShift then manages the shipping methods.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| methodId | path | integer (int32) | yes | The id of the shipping method to add the rate to. |

Body: `Shipping.Models.Write.ShippingRate`

Returns: `Envelope-Shipping.Models.Read.ShippingRate`

## DELETE Shipping/Rate/{id}

Deletes a shipping rate with its customer types, customer groups and texts. Saving a market adds a free rate on shipping method 1 when the market has no active rate of exactly its country and currency. A rate with no country does not count. A method 1 rate of that country and currency, active or not, also stops the save from adding one. If you delete the market's last such rate, the next save of the market adds that free rate. To remove a free rate for good, switch it off rather than delete it. The API refuses the delete while nShift Delivery Checkout is active on any active channel, because nShift then manages the shipping methods.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| id | path | integer (int32) | yes | The id of the shipping rate to delete. |

Returns: `BaseEnvelope`

## GET Shipping/Rate/{id}

Gets a shipping rate by id, active or not.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| id | path | integer (int32) | yes | The id of the shipping rate to get. |

Returns: `Envelope-Shipping.Models.Read.ShippingRate`

## PUT Shipping/Rate/{id}

Replaces the whole shipping rate. A property left out is cleared, gets its default, or fails validation when it is required. Send back what a GET returned and change only what should change. The rate stays on its shipping method. A rate with no channel and no country shows in the checkout of every market that has its currency. Saving a market adds a free rate on shipping method 1 when the market has no active rate of exactly its country and currency. A rate with no country does not count. A method 1 rate of that country and currency, active or not, also stops the save from adding one. If you switch off the market's last such rate, or move it to another country or currency, the next save of the market adds that free rate. It adds none while a method 1 rate of that country and currency remains. To remove a free rate for good, switch it off rather than delete it. The API refuses to update a rate that stores a customer type, a country or a currency it can't show, because the update would drop that condition. Delete the rate and create it again. The API refuses the write while nShift Delivery Checkout is active on any active channel, because nShift then manages the shipping methods.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| id | path | integer (int32) | yes | The id of the shipping rate to update. |

Body: `Shipping.Models.Write.ShippingRate`

Returns: `Envelope-Shipping.Models.Read.ShippingRate`

## Schemas

### Shipping.Models.Write.ShippingRate

A price for a shipping method, and the carts it applies to. Checkout offers the first matching rate of each method, by sort order.

| Field | Type | Required | Description |
|---|---|---|---|
| Active | boolean |  | Required. Whether checkout offers the rate. |
| ChannelId | integer (int32) |  | The channel the rate applies to, or null for all channels. A rate with no channel and no country shows in the checkout of every market that has its currency. |
| Country | string |  | The country code the rate applies to, such as `SE`, or null for all countries. A rate with no channel and no country shows in the checkout of every market that has its currency. |
| Currency | string |  | Required. The currency code of the fees, such as `SEK`. Checkout offers the rate only in this currency. |
| Fee | number (double) |  | Required. The fee, 0 or more. The fee includes VAT, at the VAT rate of the order's items. |
| ReturnFee | number (double) |  | The return fee, 0 or more. Defaults to 0. An order uses it only when the account has no `ReturnFee` setting for the order's country and currency, and only when the rate has a country. |
| Conditions | Shipping.Models.Read.ShippingRateConditions |  |  |
| FreightClassId | integer (int32) |  | Required. The id of the rate's freight class. Checkout offers the rate only to a cart of exactly this class, or to any cart whose class no rate matches. |
| CustomerTypes | enum(Person, Organization)[] |  | The customer types the rate is limited to, `Person` or `Organization`. Empty means every customer. |
| CustomerGroupIds | integer (int32)[] |  | The ids of the customer groups the rate is limited to. Empty means every customer. Only `API/Shipping/Query` applies the customer groups. A storefront that reads its shipping options some other way offers the rate to every customer. |
| SortOrder | integer (int32) |  | The sort order. Defaults to 0. Checkout offers the first matching rate of each method. |
| Titles | Shared.Models.LocalizableContent[] |  | Titles that replace the method's title for this rate, per language, at most 200 characters each. Empty means the method's titles apply. |
| Subtitles | Shared.Models.LocalizableContent[] |  | Subtitles that replace the method's subtitle for this rate, per language, at most 300 characters each. Empty means the method's subtitles apply. |
| Descriptions | Shared.Models.LocalizableContent[] |  | Descriptions that replace the method's description for this rate, per language. Empty means the method's descriptions apply. |

### Envelope-Shipping.Models.Read.ShippingRate

An envelope for the result and resource returned from an action.

| Field | Type | Required | Description |
|---|---|---|---|
| Resource | Shipping.Models.Read.ShippingRate |  |  |
| Message | string |  | A status message for the action taken. |
| Details | string[] |  | Any validation messages for the data on the current action. |

### BaseEnvelope

A base envelope for the result of an action.

| Field | Type | Required | Description |
|---|---|---|---|
| Message | string |  | A status message for the action taken. |
| Details | string[] |  | Any validation messages for the data on the current action. |

### Shipping.Models.Read.ShippingRateConditions

The order values and weights a shipping rate applies to. Null means no limit.

| Field | Type | Required | Description |
|---|---|---|---|
| MinOrderValue | number (double) |  | The lowest order value the rate applies to, or null. |
| MaxOrderValue | number (double) |  | The highest order value the rate applies to, or null. |
| MinWeight | integer (int32) |  | The lowest cart weight the rate applies to, in the unit product weights use, or null. |
| MaxWeight | integer (int32) |  | The highest cart weight the rate applies to, in the unit product weights use, or null. |

### Shared.Models.LocalizableContent

A piece of localized content.

| Field | Type | Required | Description |
|---|---|---|---|
| LanguageCode | string |  | The 2-letter ISO 639-1 language code for this locale. |
| Content | string |  | The localized content. |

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

