> **Note:** Visibility status is not currently being used when generating API Blueprint files, however there are future plans to hook it up to that generator.

We have the concept of an annotation visibility "decorator" that allows you to set certain annotations as private, or explicitly public. With this additional metadata, you can do cool things like only show certain endpoints or parameters to privileged developers in your documentation.

To choose what visibility your annotation should have, suffix your annotation with either `:public` or `:private`.

```php
/**
 * @api-uri:public {Movies} /movies/+id
 * @api-uriSegment {/movies/+id} id (integer) - Movie ID
 * 
 * @api-uri:private {Films} /films/+id
 * @api-uriSegment {/films/+id} id (integer) - Film ID
 *
 * @api-throws:private {403} \Some\ErrorErrorRepresentation If the user isn't
 *    allowed to do something.
 */
public function PATCH()
{
    …
}
```

Visibility decorators are required on [`@api-param`](@api‐param), [`@api-return`](@api‐return), [`@api-throws`](@api‐throws), and [`@api-uri`](@api‐uri).