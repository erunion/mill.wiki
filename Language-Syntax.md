* [API Versioning](API-Versioning)
* [Deprecation](Deprecation)
* [Visibility](Visibility)

## Resources
| @annotation | Description |
| :--- | :--- |
| [`@api-label`](@api‐label) | Short description of what the resource handles. |

### Actions
| @annotation | Description |
| :--- | :--- |
| [`@api-capability`](@api‐capability) | Denotes a required API capability for the action. |
| [`@api-contentType`](@api‐contentType) | Denotes the `Content-Type` returned. |
| [`@api-label`](@api‐label) | Short description of what the resource action handles. |
| [`@api-minVersion`](@api‐minVersion) | Minimum version required for this action. |
| [`@api-param`](@api‐param) | A request parameter for this action. |
| [`@api-return`](@api‐return) | A representation that is returned in a request. |
| [`@api-scope`](@api‐scope) | Required authentication token scope necessary for the action. |
| [`@api-throws`](@api‐throws) | An exception or error that may be thrown in the action. |
| [`@api-uri`](@api‐uri) | Denotes a URI that this action services. |
| [`@api-uriSegment`](@api‐uriSegment) | Describes parameters for the URI. |

## Representations
| @annotation | Description |
| :--- | :--- |
| [`@api-capability`](@api‐capability) | Denotes a required API capability for this representation field. |
| [`@api-field`](@api‐field) | Describes a piece of data in the representation that an action can return. |
| [`@api-label`](@api‐label) | Short description of what the representation field is. |
| [`@api-options`](@api‐options) | Describes a enumerated list of options a field can return. |
| [`@api-see`](@api‐see) | A look-around reference that lets you link related documentation into a representation. |
| [`@api-subtype`](@api‐subtype) | Describes the content that exists inside of a parent [`@api-type`](@api‐type). |
| [`@api-type`](@api‐type) | Describes the type of data a representation field contains. |