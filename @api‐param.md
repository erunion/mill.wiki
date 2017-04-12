A request parameter that can be supplied to a resource action.

## Syntax
> @api-param:visibility {type} variable \[value1|value2\] (optional) +capability+ description

## Requirements
| Required? | Needs a visibility | Supports versioning | Supports deprecation |
| :--- | :--- | :--- | :--- |
| 🚫 | ✅ | ✅ | ✅ |

## Breakdown
| Tag | Description | Optional |
| :--- | :--- | :--- |
| `:visibility` | [Visibility decorator](Visibility) | ✅ |
| `{type}` | This can be a reference to the type of variable that is being passed in (string, boolean, array, etc.), or can be one of the [tokens](#tokens) that are configured for your API. | 🚫 |
| `variable` | This is the name of the variable that the developer should pass in the request. | 🚫 |
| `\[value1|value2\]` | This is a list of available values that the developer can use with this parameter. | ✅ |
| `(optional)` | Flag that indicates that the parameter is, well, optional. | ✅ |
| `+capability+` | Defined capability that the instance developer's application should possess. | ✅ |
| `description` | Description of what the parameter is for. | 🚫 |

### Supported Types
| Type | Blueprint conversion |
| :--- | :--- |
| array | array |
| boolean | boolean |
| datetime | string |
| float | number |
| enum | enum |
| integer | number |
| number | number |
| object | object |
| string | string |
| timestamp | string |

## Tokens
Because writing out the same parameter for a large number of endpoints can get tiring, we have a system in place that allows you to configure tokens, which act as kind of a short-code for a parameter:

In your [`mill.xml`](Configuration) file:

```xml
<parameterTokens>
    <token name="page">{integer} page (optional) The page number to show.</token>
    <token name="per_page">{integer} per_page (optional) Number of items to show on each page. Max 100.</token>
    <token name="filter">{string} filter (optional) Filter to apply to the results.</token>
</parameterTokens>
```

And then you can just reference the token as part of [`@api-param`](@api-param):

```php
@api-param:public {page}
```

You can also pass in a required capability, or override available values into tokens, just as you would with a regular parameter:

```php
@api-param:public {filter} [embeddable|playable] +capability+
```

## Examples
Using a token:

```php
@api-param:public {page}
```

Using a token with available values:

```php
@api-param:public {filter} [embeddable|playable]
```

With a capability:

```php
@api-param:public {string} locked_down +AnotherRequiredCapability+ This is a cool thing
```

Normal usage with available options:

```php
@api-param:public {string} __testing [true|false] Because reasons
```
