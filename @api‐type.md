This describes the type of data that a representation data field contains.

## Syntax
> @api-type typeName

## Requirements
| Required? | Needs a visibility | Supports versioning | Supports deprecation |
| :--- | :--- | :--- | :--- | 
| ✅  | 🚫 | ✅  | 🚫 |

## Available Types
| Type | Allows subtype | Requires subtype | Requires options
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
    ...

    /**
     * @api-label The canonical relative URI for the user
     * @api-field uri
     * @api-type uri
     */        
    'uri' => sprintf('/users/%d', $user->id),

    ...

    /**
     * @api-label A list of ratings that have been applied to this object
     * @api-field content_rating
     * @api-type enum
     * @api-options [plus|pro|basic]
     */
    'content_rating' => $content_rating,

    ...
];
```