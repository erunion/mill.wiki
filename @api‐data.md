This describes a piece of data within a representation that a resource action can return.

## Syntax
```
@api-data fieldName `sampleData` (type, required|optional, capabilityName) - Description
    + Members
        - `option` - Option description
```

## Requirements
| Required? | Needs a visibility | Supports versioning | Supports deprecation |
| :--- | :--- | :--- | :--- |
| 🚫 | 🚫 | ✅ | 🚫 |

## Breakdown
| Tag | Description | Optional |
| :--- | :--- | :--- |
| `fieldName` | The data in a representation that you're documenting. So if your representation has a `link`, `field_name` would be `link`. If you're documenting nested objects, you should use dot-notation to map out the field name. So say you have a `metadata[connections][albums]` array in your representation, the `field_name` would then be `metadata.connections.albums`. | 🚫 |
| `sampleData` | This is a sample of what the contents of the representation data can contain. For example, this returns a number, this can be "50". | ✅ |
| `type` | This describes the type of data that a representation data field contains. | 🚫 |
| `required\|optional` | A flag that indicates that the parameter is, well, optional. If nothing is supplied, it defaults to being `optional`. | ✅ 
| `capabilityName` | Defined capability that the developers application should possess. | ✅ |
| `Description` | A description for that this data is. | 🚫 |
| Members | If this parameter has acceptable values (like in the case of an `enum` type), you can document those values here along with a description for what the value is, or means. | ✅ |

## Available Types
| Type | Allows subtype | Requires [`@api-subtype`](@api-subtype) | Requires options |
| :--- | :--- | :--- | :--- |
| array | ✅ | 🚫 | 🚫 |
| boolean | 🚫 | 🚫 | 🚫 |
| datetime | 🚫 | 🚫 | 🚫 |
| enum | 🚫 | 🚫 | ✅  |
| number | 🚫 | 🚫 | 🚫 |
| object | 🚫 | 🚫 | 🚫 |
| representation | ✅ | ✅ | 🚫 |
| string | 🚫 | 🚫 | 🚫 |
| timestamp | 🚫 | 🚫 | 🚫 |
| uri | 🚫 | 🚫 | 🚫 |


## Examples
```php
$representation = [
    …

    /**
     * @api-label The canonical relative URI for the user
     * @api-field uri
     * @api-type uri
     */
    'uri' => sprintf('/users/%d', $user->id),

    /**
     * @api-label The user's metadata
     * @api-field metadata
     * @api-type object
     */
    'metadata' => [
        /**
         * @api-label A list of resource URIs related to the user
         * @api-field metadata.connections
         * @api-type object
         */
        'connections' => [
            /**
             * @api-label Information about the albums created by this user
             * @api-field metadata.connections.albums
             * @api-type object
             */
            'albums' => [
                /**
                 * @api-label API URI that resolves to the connection data.
                 * @api-field uri
                 * @api-type uri
                 */
                'uri' => sprintf('/users/%s/albums', $user->id),

                /**
                 * @api-label An array of HTTP methods allowed on this URI.
                 * @api-field options
                 * @api-type array
                 */
                'options' => ['GET'],

                /**
                 * @api-label Total number of items on this connection.
                 * @api-field total
                 * @api-type number
                 */
                'total' => $user->getAlbums()->total
            ]
        ]
    ],

    …
];
```

```php
$representation = [
    …

    /**
     * @api-label MPAA rating
     * @api-field content_rating
     * @api-type enum
     * @api-options [G|PG|PG-13|R|NC-17|X|NR|UR]
     */
    'content_rating' => $content_rating,

    …
];
```