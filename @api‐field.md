This describes a piece of data in the representation that a resource action can return.

## Syntax
> @api-field field_name

## Requirements
| Required? | Needs a visibility | Supports versioning | Supports deprecation |
| :--- | :--- | :--- | :--- | 
| ✅  | 🚫 | ✅  | 🚫 |

## Breakdown
| Tag | Description | Optional |
| :--- | :--- | :--- |
| `field_name` | The data in a representation that you're documenting. So if your representation has a `link`, `field_name` would be `link`. If you're documenting nested objects, you should use dot-notation to map out the field name. So say you have a `metadata[connections][albums]` array in your representation, the `field_name` would then be `metadata.connections.albums`. | 🚫 |

## Examples
```php
$representation = [
    ...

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

    ...
];
```