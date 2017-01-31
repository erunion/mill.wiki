* [Options](#options)
* [Parameters](#parameters)
* [Notes](#notes)
* [XSD](#xsd)

In order to instruct Mill on where to look for documentation, and any constraints you may have, Mill requires the use of an XML configuration file (`mill.xml`).

```xml
<?xml version="1.0" encoding="UTF-8"?>
<mill
    name="Movie showtimes API"
    sinceApiVersion="1.0"
    defaultApiVersion="1.1"
    latestApiVersion="1.2"
    bootstrap="vendor/autoload.php"
>
    <controllers>
        <filter>
            <directory name="src/Controllers/" suffix=".php" />
        </filter>
    </controllers>

    <representations>
        <filter>
            <directory name="src/Representations/" method="create" suffix=".php"  />

            <class name="\My\Application\Representations\Representation" noMethod="true" />

            <exclude>
                <class name="\My\Application\Representations\Error" />
                <class name="\My\Application\Representations\CodedError" />
            </exclude>
        </filter>

        <errors>
            <class name="\My\Application\Representations\Error" needsErrorCode="false" />
            <class name="\My\Application\Representations\CodedError" needsErrorCode="true" />
        </errors>
    </representations>
</mill>
```

### Options
| Option | Optional |Description |
| --- | --- | --- |
| `sinceApiVersion` | 🚫 | This is the first version of your API. eg: "1.0" |
| `defaultApiVersion` | ✅ | If you happen to have a latest API version that's different than that normal developers of your API get, this is your "default" API version. So if your latest is "1.2", but normal users are on "1.1", this would be "1.1". |
| `latestApiVersion` | ✅ | The absolute latest version of your API. |
| `bootstrap` | 🚫 | Relative path to a PHP bootstrap file that will get loaded before Mill does any work. This is usually a Composer `vendor/autoload.php` file. This is necessary so Mill can access, and parse your API classes for documentation. |

### Parameters
#### `<controllers>`
The `<controllers>` parameter lets you inform Mill on where your API controllers live. You can:

* Use `<directory>` elements to specify a directory name (and `suffix`).
* Specify a `<class>` element for a specific, fully-qualified class name.
* Add in an `<excludes>` block, with `<class>` elements for excluding specific controllers from being parsed.

#### `<representations>`
The `<representations`> parameter lets you inform Mill on where your API data representations (the content that your controllers` return, live. You can:

* Use `<directory>` elements to specify a directory name (and `suffix`).
  * Add in a `method` attribute so Mill knows the method to pull representation documentation from.
* Specify a `<class>` element for a specific, fully-qualified class name.
  * Add in a `method` attribute.
    * If the representation doesn't have a method, or documentation, you can specify `noMethod="true"`.
* Add in an `<excludes>` block, with `<class>` elements for excluding specific controllers from being parsed.

##### `<errors>`
The representation `<errors>` parameter lets you tell Mill where your error representations are (the content that is returned from [`@api-throws`](@api‐throws) annotations. Here you can specify a `<class>` with a a fully-qualified class name. 

A required attribute for the `<class>` element here, is `needsErrorCode`, which tells Mill if your error representation handles, and returns, a unique error code. The way that looks in your documentation is:

```php
/**
 * ...
 *
 * @api-throws:public {403} \ErrorRepresentation (\AppError::USER_NOT_ALLOWED) 
 *     If the user isn't allowed to do something.
 */
public function PATCH()
{
    ...
}
```

Here, `\ErrorRepresentation` would have `needsErrorCode="true"`.

#### `<capabilities>`
If your API has a capability-backed permission system for granting certain endpoints, or data in representations, to specific users, you should use this to document that.

```xml
<capabilities>
    <capability name="BUY_TICKETS" />
    <capability name="MOVIE_RATINGS" />
    <capability name="NONE" />
</capabilities>
```

You can find usage details for capabilities in the [`@api-capability`](@api‐capability), [`@api-param`](@api‐param), [`@api-return`](@api‐return), and [`@api-throws`](@api‐throws) documentation.

#### `<scopes>`
If your API has an authentication system that requires a specific scope(s) for using an API endpoint, use this to document those.

Example:

```xml
<scopes>
    <scope name="create" />
    <scope name="delete" />
    <scope name="edit" />
    <scope name="public" />
</scopes>
```

You can find usage details for scopes in the [`@api-scope`](@api‐scope) documentation.

#### `<parameterTokens>`
Parameter tokens allow you to create a [`@api-param`](@api‐param) shortcode to save time for common elements in your API (like paging or sorting).

Example:

```xml
<parameterTokens>
    <token name="page">{int} page (optional) The page number to show.</token>
    <token name="per_page">{int} per_page (optional) Number of items to show on each page. Max 100.</token>
    <token name="filter">{string} filter (optional) Filter to apply to the results.</token>
</parameterTokens>
```

You can find usage details for parameter tokens in the [`@api-param`](@api‐param#tokens) documentation.

#### `<uriSegments>`
#### `<translations>`
The uriSegment translations section allows you to set up translation elements for [`@api-uriSegment`](@api‐uriSegment) annotations. Say, in your code, the route for a video is at `/videos/+video_id`, but in your documentation, you want it to just say `/videos/+id`, this is the place todo that.

Example:

```xml
<uriSegments>
    <translations>
        <translation from="id" to="video_id" />
    </translations>
</uriSegments>
```

### Notes
* **For all directory paths, they should be relative to the location of your `mill.xml` configuration file.**
* If you specify a controller, representation, capability, or scope in your documentation that hasn't been configured here, API documentation generation will fail with errors.

### XSD
If you wish to use it for a reference, Mill has an included [XML schema definition](https://github.com/vimeo/mill/blob/master/config.xsd)