This corresponds to an available user authentication token scope (ex. "create", "edit", "interact`, etc.) that is required for a resource action, or a representation datapoint.

## Syntax
```
@api-scope scope description
```

## Requirements
| Required? | Needs a visibility | Supports versioning | Supports deprecation |
| :--- | :--- | :--- | :--- |
| 🚫 | 🚫 | 🚫 | 🚫 |

## Breakdown
| Tag | Description | Optional |
| :--- | :--- | :--- |
| `scope` | Authentication scope required for the resource action. | 🚫 |
| `description` | Description for what the required scope is, or is used for. | ✅ |

## Examples
```php
/**
 * …
 *
 * @api-scope edit
 *
 * …
 */
public function PATCH()
{
    …
}
```

```php
/**
 * @api-data director (\Mill\Examples\Showtimes\Representations\Person) - Director
 * @api-scope public
 */
```
