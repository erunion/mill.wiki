This designates the Content-Type that a resource action returns.

## Syntax
> @api-contentType content-type

## Requirements
| Required? | Needs a visibility | Supports versioning | Supports deprecation |
| :--- | :--- | :--- | :--- | 
| ✅  | 🚫 | 🚫 | 🚫 |

### Breakdown
| Tag | Description | Optional |
| :--- | :--- | :--- |
| `content-type` | HTTP Content-Type that a resource action returns. Example: `application/json` | 🚫 |

## Examples
```php
/**
 * ...
 * @api-contentType application/json
 * ...
 */
public function PATCH()
{
    ...
}
```