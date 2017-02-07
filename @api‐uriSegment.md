This allows you to describe the segments, or parameters, of a particular resource action URI.

## Syntax
> @api-uriSegment {uri} {type} variable \[value1|value2\] description

## Requirements
| Required? | Needs a visibility | Supports versioning | Supports deprecation |
| :--- | :--- | :--- | :--- | 
| 🚫 | 🚫 | 🚫 | 🚫 |

## Breakdown
| Tag | Description | Optional |
| :--- | :--- | :--- |
| `uri` | This is the corresponding [`@api-uri`](@api-uri) URI that this segment/parameter exists on. As with , it's recommended that these conform to [RFC 3986](https://tools.ietf.org/html/rfc3986) and [RFC 6570](https://tools.ietf.org/html/rfc6570). | 🚫 |
| `{type}` | This can be a reference to the type of variable that is being passed in (string, boolean, array, etc.), into the accompanying URI. | 🚫 |
| `variable` | This is the name of the parameter that is used in the URI. | 🚫 |
| `[value1|value2]` | This is a list of available values that the developer can use with this URI parameter. | ✅ |
| `description` | Description of what the parameter is for. | 🚫 |

## Examples
```php
/**
 * ...
 *
 * @api-uri:private:deprecated {Movies} /movies/+id
 * @api-uriSegment {/movies/+id} {integer} id Movie ID
 *
 * ...
 */
public function PATCH()
{
    ...
}
```