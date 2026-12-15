# ProductImage

Generated on 2026-12-15 from the Sonora Management API spec. Do not edit; regenerate with `node scripts/sync-api-spec.js`.

Paths are relative to the base URL the scripts already hold, so pass them to `--path` as written.

| Method | Path | Summary |
|---|---|---|
| DELETE | `Product/{productId}/Image/{imageName}` | Delete product image |
| POST | `Product/{productId}/Image/{imageName}` | Add product image |
| PUT | `Product/{productId}/Image/{imageName}` | Add/update product image |
| PUT | `Product/{productId}/ImageRelation/{imageName}` | Add existing image to product |
| PUT | `Product/ImageRelation/{imageName}` | Add existing image to products (batch) |

## Pitfalls

Behaviour the spec does not state. Read before writing to this resource. Items marked *(unverified)* were reported from another client and have not been reproduced against a live account; trust them less, and read back to check.

- **Image names share one namespace across the whole account.** A `PUT` with a file name that already
  exists overwrites that file for **every product that uses it**, not just this one. Use a name unique
  to the product unless replacing the shared file is the point. *(unverified)*
- **`PUT` keeps the exact name and overwrites; `POST` adds a suffix on a clash** (`6438.jpg` becomes
  `6438_1.jpg`). Take the stored name from `Resource.FileName` in the response rather than assuming it.
- **The main image is the one with the lowest `Order`**, not a primary flag. Setting
  `isPrimaryImage` on its own does not move an image into the main slot, and deleting the main image
  leaves the slot empty until another image is moved to the lowest position. There is no reorder
  endpoint: re-`PUT` the image with `position` to move it. *(unverified)*
- **`DELETE` removes the product's link to the image**, not the media file, which other products may
  share. *(unverified)*
- **`send.js` sends text bodies only**, so it cannot upload image bytes. Link an image already in the
  media library with `PUT Product/{productId}/ImageRelation/{imageName}`, and say so if a real upload
  is needed.

## DELETE Product/{productId}/Image/{imageName}

Deletes an image on a product. Does not delete the physical image file from storage. On an account using Assets Library, imageName is the image's path, such as products/shirts/front.jpg, and the image stays in Assets Library.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| productId | path | string | yes | The id of the product to update. |
| imageName | path | string | yes | The file name of the image to delete. On an account using Assets Library, the image's path. |
| productIdType | query | enum(0, 1, 2, 3) |  | The type of product id supplied. 0 = Internal. Internal product id set by Geins. Eg: 10001. 1 = ArticleNumber. Article number set by customer. Eg: ABC123. 2 = MarketPrefixedInternal. Internal product id set by Geins, prefixed with market. Eg: SE10001. 3 = MarketPrefixedArticleNumber. Article number set by customer, prefixed with market. Eg: SEABC123. |

Returns: `BaseEnvelope`

## POST Product/{productId}/Image/{imageName}

Uploads a new image on a product. If an image with the same file name already exists, the image will still be uploaded but with a new unique name. The image is included in the body of the request as binary data. On an account using Assets Library, imageName is the path the new image gets, such as products/shirts/front.jpg, and the response includes its Path and Url. A name with no folder, such as front.jpg, puts the image in the root of Assets Library.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| productId | path | string | yes | The id of the product to update. |
| imageName | path | string | yes | The file name of the image that is uploaded. On an account using Assets Library, the image's path. |
| position | query | integer (int32) |  | The relative position of the image in the list of images for the product. Will default to 1 if not set. |
| isPrimaryImage | query | boolean |  | Specifies whether this image is the primary image on the product. Will not remove the image as primary image if set to false. |
| productIdType | query | enum(0, 1, 2, 3) |  | The type of product id supplied. 0 = Internal. Internal product id set by Geins. Eg: 10001. 1 = ArticleNumber. Article number set by customer. Eg: ABC123. 2 = MarketPrefixedInternal. Internal product id set by Geins, prefixed with market. Eg: SE10001. 3 = MarketPrefixedArticleNumber. Article number set by customer, prefixed with market. Eg: SEABC123. |

Body: `string (binary)`

Returns: `Envelope-Product.Models.Read.UploadedImage`

## PUT Product/{productId}/Image/{imageName}

Creates or updates an image on a product. If an image with the same file already exists it will be replaced. The image is included in the body of the request as binary data. On an account using Assets Library, imageName is the path of an existing image, such as products/shirts/front.jpg, and the response includes its Path and Url. This route only replaces an image there and does not create one: a path with no image in Assets Library answers 404. Upload a new image with POST (Add product image). A name with no folder, such as front.jpg, is a path in the root of Assets Library.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| productId | path | string | yes | The id of the product to update. |
| imageName | path | string | yes | The file name of the image that is uploaded. On an account using Assets Library, the image's path. |
| position | query | integer (int32) |  | The relative position of the image in the list of images for the product. For new images this will default to 1 if not set. Leave as null to not change the position on an existing image. |
| isPrimaryImage | query | boolean |  | Specifies whether this image is the primary image on the product. Will not remove the image as primary image if set to false. |
| productIdType | query | enum(0, 1, 2, 3) |  | The type of product id supplied. 0 = Internal. Internal product id set by Geins. Eg: 10001. 1 = ArticleNumber. Article number set by customer. Eg: ABC123. 2 = MarketPrefixedInternal. Internal product id set by Geins, prefixed with market. Eg: SE10001. 3 = MarketPrefixedArticleNumber. Article number set by customer, prefixed with market. Eg: SEABC123. |

Body: `string (binary)`

Returns: `Envelope-Product.Models.Read.UploadedImage`

## PUT Product/{productId}/ImageRelation/{imageName}

Adds an existing image file name to a product without uploading a new image. On an account using Assets Library, imageName is the image's path, such as products/shirts/front.jpg, and the response includes its Path and Url.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| productId | path | string | yes | The id of the product to update. |
| imageName | path | string | yes | The name of the existing image to set on the product. On an account using Assets Library, the image's path. |
| position | query | integer (int32) |  | The relative position of the image in the list of images for the product. Will default to 1 if not set. |
| isPrimaryImage | query | boolean |  | Specifies whether {imageName} should be set as the primary image of the product. |
| productIdType | query | enum(0, 1, 2, 3) |  | The type of product id supplied in {productId}. 0 = Internal. Internal product id set by Geins. Eg: 10001. 1 = ArticleNumber. Article number set by customer. Eg: ABC123. 2 = MarketPrefixedInternal. Internal product id set by Geins, prefixed with market. Eg: SE10001. 3 = MarketPrefixedArticleNumber. Article number set by customer, prefixed with market. Eg: SEABC123. |

Returns: `Envelope-Product.Models.Read.UploadedImage`

## PUT Product/ImageRelation/{imageName}

Adds an existing image file name to multiple products without uploading a new image. Maximum 10000 products can be updated in one call. On an account using Assets Library, imageName is the image's path, such as products/shirts/front.jpg.

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| imageName | path | string | yes | The name of the existing image to set on the products. On an account using Assets Library, the image's path. |
| position | query | integer (int32) |  | The relative position of the image in the list of images for the products. Will default to 1 if not set. |
| isPrimaryImage | query | boolean |  | Specifies whether {imageName} should be set as the primary image of the products. |
| productIdType | query | enum(0, 1, 2, 3) |  | The type of product id supplied in the request body. 0 = Internal. Internal product id set by Geins. Eg: 10001. 1 = ArticleNumber. Article number set by customer. Eg: ABC123. 2 = MarketPrefixedInternal. Internal product id set by Geins, prefixed with market. Eg: SE10001. 3 = MarketPrefixedArticleNumber. Article number set by customer, prefixed with market. Eg: SEABC123. |

Body: `Product.Models.Write.ImageRelationBatchItem[]`

Returns: `Product.Models.ImageRelationBatchEnvelope`

## Schemas

### BaseEnvelope

A base envelope for the result of an action.

| Field | Type | Required | Description |
|---|---|---|---|
| Message | string |  | A status message for the action taken. |
| Details | string[] |  | Any validation messages for the data on the current action. |

### Envelope-Product.Models.Read.UploadedImage

An envelope for the result and resource returned from an action.

| Field | Type | Required | Description |
|---|---|---|---|
| Resource | Product.Models.Read.UploadedImage |  |  |
| Message | string |  | A status message for the action taken. |
| Details | string[] |  | Any validation messages for the data on the current action. |

### Product.Models.Write.ImageRelationBatchItem

Existing image relation values for a product (batch).

| Field | Type | Required | Description |
|---|---|---|---|
| Id | string |  | A value to uniquely identity a single product. This value can represent different fields, depending on configuration. |

### Product.Models.ImageRelationBatchEnvelope

The response of a product image relation batch request.

| Field | Type | Required | Description |
|---|---|---|---|
| Message | string |  | Information about the outcome of the request. |
| Invalid | Product.Models.Write.ImageRelationBatchItem[] |  | Supplied image relation batch items that failed validation. |
| NotFound | Product.Models.Write.ImageRelationBatchItem[] |  | Supplied image relation batch items that were technically valid, but couldn't be found. |
| UpdateCount | integer (int32) |  | Number of image relation updates resulting from the request. |

### Product.Models.Read.UploadedImage

| Field | Type | Required | Description |
|---|---|---|---|
| FileName | string |  | The image's file name. |
| Path | string |  | The image's path in Assets Library. Only on an account using Assets Library. |
| Url | string |  | The image's URL. Only on an account using Assets Library. |

