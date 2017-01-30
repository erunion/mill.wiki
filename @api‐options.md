This describes a representation data that returns an enumerated list of expected items. 

This is only available on the `enum` [`@api‐type`](@api‐type).

## Syntax
> @api-options [option1|option2|option3]

## Requirements
| Required? | Needs a visibility | Supports versioning | Supports deprecation |
| :--- | :--- | :--- | :--- | 
| ✅ * | 🚫 | ✅ | 🚫 |

## Breakdown
| Tag | Description | Optional |
| :--- | :--- | :--- |
| `[option1|option2|option3]` | A pipe-delimited list of available enumerated options. | 🚫 |

## Examples
```php
$representation = [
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