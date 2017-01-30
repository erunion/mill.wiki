A short description of what the resource, resource action, or representation field handles.

## Syntax
> @api-label description

## Requirements
| Required? | Needs a visibility | Supports versioning | Supports deprecation |
| :--- | :--- | :--- | :--- | 
| ✅  | 🚫 | 🚫 | 🚫 |

## Breakdown
| Tag | Description | Optional |
| :--- | :--- | :--- |
| `description` | Description of what resource, resource action, or representation field handles. | 🚫 |

## Examples
On a resource:

```php
/**
 * @api-label Videos
 */
class Controller
{
    ...
}
```

On a resource action:

```php
/**
 * @api-label Update data on a group of videos.
 * ...
 */
public function PATCH()
{
    ...
}
```

On a representation field:

```php
$representation = [
    ...

    /**
     * @api-label Description
     * @api-field description
     * @api-type string
     */
    'description' => $this->movie->description,

    ...
];
```