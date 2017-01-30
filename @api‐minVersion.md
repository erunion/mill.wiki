This allows you to denote the minimum API version required for a resource action.

## Syntax
> @api-minVersion version

## Requirements
| Required? | Needs a visibility | Supports versioning | Supports deprecation |
| :--- | :--- | :--- | :--- | 
| 🚫 | 🚫 | 🚫 | 🚫 |

## Breakdown
| Tag | Description | Optional |
| :--- | :--- | :--- |
| `version` | A specific, minimum API version required for a resource action. | 🚫 

## Examples
```php
/**
 * ...
 * @api-minVersion 3.2
 * ...
 */
public function PATCH()
{
    ...
}
```