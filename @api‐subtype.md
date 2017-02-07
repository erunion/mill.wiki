This describes the content that exists inside of the supported parent [`@api-type`](@api‐type). 

This is only allowed on representation fields who's [`@api-type`](@api‐type) is either `array` or `representation`.

## Syntax
> @api-subtype identifier

## Requirements
When `representation`:

| Required? | Needs a visibility | Supports versioning | Supports deprecation |
| :--- | :--- | :--- | :--- | 
| ✅ | 🚫 | ✅ | 🚫 |

When `array`:

| Required? | Needs a visibility | Supports versioning | Supports deprecation |
| :--- | :--- | :--- | :--- | 
| 🚫 | 🚫 | ✅ | 🚫 |

## Breakdown
| Tag | Description | Optional |
| :--- | :--- | :--- |
| `identifier` | This is an identifier for what is contained within the parent [`@api-type`](@api‐type) data. Say if [`@api-type`](@api‐type) is `array`, this might be `object`, or if [`@api-type`](@api‐type) is `representation`, this might be `\SomeFullyQualifiedClass`. Note that if [`@api-type`](@api‐type) is `representation`, then the subtype identifier **must** be a fully qualified class name. |

## Examples
On an array:

```php
$representation = [
    ...

    /**
     * @api-label MPAA rating
     * @api-field content_rating
     * @api-type array
     * @api-subtype object
     */
    'content_rating' => $content_rating,

    ...
];
```

On a representation:

```php
$representation = [
    ...
    
    /**
     * @api-label Pictures
     * @api-field pictures
     * @api-type representation
     * @api-subtype \PictureRepresentation
     */
    'pictures' => (new \PictureRepresentation)->create(),

    ...
];
```