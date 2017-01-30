This is a look-around reference that allows you to pull in related documentation into a representation.

## Syntax
> @api-see \Class::method prefix

## Requirements
| Required? | Needs a visibility | Supports versioning | Supports deprecation |
| :--- | :--- | :--- | :--- | 
| 🚫 | 🚫 | 🚫  | 🚫 |

## Breakdown
| Tag | Description | Optional |
| :--- | :--- | :--- |
| `\Class::method` | This is a fully qualified class name and method where the related representation that you want to import exists. | 🚫 |
| `prefix` | If you want to prefix the imported documentation with a [`@api-field`](@api‐field) name prefix, do so here. | ✅ |

## Examples
```php
$representation = [
    ...

    /**
     * @api-label Privacy settings
     * @api-field privacy
     * @api-type object
     * @api-see \MyApplication\SomeRepresentation::getPrivacy privacy
     */
    'privacy' => $this->getPrivacy($object, $request)

    ...
];
```

```php
private function getPrivacy($object, $request)
{
    return [
        /**
         * @api-label Download permission setting
         * @api-field download
         * @api-type boolean
         */
        'download' => true
    ];
}
```

From here, `download` will be imported into the representation documentation as `privacy.download`.