This describes the type of data that a representation data field contains.

## Syntax
> @api-type type

## Requirements
| Required? | Needs a visibility | Supports versioning | Supports deprecation |
| :--- | :--- | :--- | :--- | 
| ✅  | 🚫 | ✅  | 🚫 |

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
    ...

    /**
     * @api-label The canonical relative URI for the user
     * @api-field uri
     * @api-type uri
     */        
    'uri' => sprintf('/users/%d', $user->id),

    ...

    /**
     * @api-label MPAA rating
     * @api-field content_rating
     * @api-type enum
     * @api-options [G|PG|PG-13|R|NC-17|X|NR|UR]
     */
    'content_rating' => $content_rating,

    ...
];
```