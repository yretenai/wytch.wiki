This page will describe the ActivityPub namespace contexts.

V1: https://purl.org/wytchspace/ns/ap/1.0.jsonld

## Index of Terms

| Type         | List |
| ------------ | ----------- |
| Term         | [iconDecoration](#icondecoration), [textTransformation](#texttransformation), [authorization](#authorization), [authorizationscheme](#authorizationscheme), [reason](#reason), [license](#license), [position](#position), [rotation](#rotation), [scale](#scale), [asset](#asset), [gltfOverride](#gltfoverride) |
| Enums        | [IRIHashedPasscodeScheme](#irihashedpasscodescheme), [OneTimeAccessTokenScheme](#onetimeaccesstokenscheme), [PermanentAccessTokenScheme](#permanentaccesstokenscheme), [WorldFullReason](#worldfullreason), [NoAccessReason](#noaccessreason), [InvalidAuthorizationReason](#invalidauthorizationreason), [TimeoutReason](#timeoutreason), [CatEarsDecoration](#catearsdecoration), [NyaaTextTransformation](#nyaatexttransformation),  |

## Terms 

### iconDecoration

| Term Name:   | iconDecoration |
| ------------ | ----------- |
| URI          | https://purl.org/wytchspace/ns/ap/1.0#iconDecoration|
| Label        | Icon Decoration |
| Description  | Describes an enum used to determine the decoration set used for an icon |
| Comment      | Can be any literal but should be mapped to an enum such as `CatEarsDecoration` |
| Note         | inherits [misskey:isCat](https://misskey-hub.net/ns.html#iscat) as `CatEarsDecoration` |

### textTransformation

| Term Name:   | textTransformation |
| ------------ | ----------- |
| URI          | https://purl.org/wytchspace/ns/ap/1.0#textTransformation |
| Label        | Text Transformation |
| Description  | Describes an enum used to determine the text transformation used on the content |
| Comment      | Can be any literal but should be mapped to an enum such as `NyaaTextTransformation` |
| Note         | inherits [misskey:isCat](https://misskey-hub.net/ns.html#iscat) as `NyaaTextTransformation` |

### authorization

| Term Name:   | authorization |
| ------------ | ----------- |
| URI          | https://purl.org/wytchspace/ns/ap/1.0#authorization |
| Label        | Authorization |
| Description  | Provides an authorization token described in [GameSession](https://github.com/yretenai/wytch/wiki/GameSession#requests-to-join-world-servers) |
| Comment      | Must be a valid string |
| Note         | Is dependent on [authorizationScheme](#authorizationScheme) |

### authorizationScheme

| Term Name:   | authorizationScheme |
| ------------ | ----------- |
| URI          | https://purl.org/wytchspace/ns/ap/1.0#authorizationScheme |
| Label        | Authorization Scheme |
| Description  | Describes an enum used to determine what kind of authorization scheme is used for the authorization field, described in [GameSession](https://github.com/yretenai/wytch/wiki/GameSession#requests-to-join-world-servers) |
| Comment      | Can be any literal but should be mapped to an enum such as `IRIHashedPasscodeScheme` |
| Note         | Is dependent on [authorization](#authorization) |

### reason

| Term Name:   | reason |
| ------------ | ----------- |
| URI          | https://purl.org/wytchspace/ns/ap/1.0#reason |
| Label        | Reason |
| Description  | Describes an enum used to determine what kind of reason is provided for a failure state (such as `Reject`) |
| Comment      | Can be any literal but should be mapped to an enum such as `TimeoutReason` |
| Note         | Is dependent on [authorization](#authorization) |

### license

| Term Name:   | license |
| ------------ | ----------- |
| URI          | https://purl.org/wytchspace/ns/ap/1.0#license |
| Label        | License |
| Description  | Describes the license or copyright holder of the object. |
| Comment      | Non-normative formatting is `SPDX-Identifier; Name <contact>` i.e. `PD; Ada <ada@example>` |
| Note         | Normative type is `string \| link \| @id`, @id MAY point to a `schema:CreativeWork` |

### position

| Term Name:   | position |
| ------------ | ----------- |
| URI          | https://purl.org/wytchspace/ns/ap/1.0#position |
| Label        | Position |
| Description  | An ordered set of no more than 3 double precision floating point values. |
| Comment      | Any excess value is ignored. Any less than 3 is assumed zero. Up direction is Y+, Left direction is X-. |

### rotation

| Term Name:   | rotation |
| ------------ | ----------- |
| URI          | https://purl.org/wytchspace/ns/ap/1.0#rotation |
| Label        | Rotation |
| Description  | An ordered set of no more than 4 double precision floating point values. |
| Comment      | Any excess value is ignored. If the set is 3 values, it is assumed to be an XYZ Euler value. Any less than 3 is considered invalid and ignored. |

### scale

| Term Name:   | scale |
| ------------ | ----------- |
| URI          | https://purl.org/wytchspace/ns/ap/1.0#scale |
| Label        | Scale |
| Description  | An ordered set of no more than 3 double precision floating point values. |
| Comment      | Any excess value is ignored. Any less than 3 is assumed zero. |

### asset

| Term Name:   | asset |
| ------------ | ----------- |
| URI          | https://purl.org/wytchspace/ns/ap/1.0#asset |
| Label        | glTF Override |
| Description  | Points to one or more `ap:Link` objects, pointing to a `model/gltf+json` or `model/gltf+binary` file. |
| Comment      | This is done so an asset is not loaded multiple times for each instance. |

### gltfOverride

| Term Name:   | gltfOverride |
| ------------ | ----------- |
| URI          | https://purl.org/wytchspace/ns/ap/1.0#gltfOverride |
| Label        | glTF Override |
| Description  | An overlayable graph on top of the glTF document. |
| Comment      | This can be any valid json object. |

## Enums

### IRIHashedPasscodeScheme

| Term Name:   | IRIHashedPasscodeScheme |
| ------------ | ----------- |
| URI          | https://purl.org/wytchspace/ns/ap/1.0#IRIHashedPasscodeScheme |
| Label        | IRI Hashed Passcode Scheme |
| Description  | A simple one-time hashed passcode scheme. |
| Predicate    | [authorizationScheme](#authorizationscheme) |
| Comment      | The `published` timestamp is used as a salting value. |
| Algorithm    | `SHA256(fullActorIri + "#" + published.unixMiliseconds + "#" + passcode)` |

### OneTimeAccessTokenScheme

| Term Name:   | OneTimeAccessTokenScheme |
| ------------ | ----------- |
| URI          | https://purl.org/wytchspace/ns/ap/1.0#OneTimeAccessTokenScheme |
| Label        | One Time Access Token Scheme |
| Description  | A token which expires after it has been used in one message. |
| Predicate    | [authorizationScheme](#authorizationscheme) |
| Comment      | The server which granted the token may expire it before use. |

### PermanentAccessTokenScheme

| Term Name:   | PermanentAccessTokenScheme |
| ------------ | ----------- |
| URI          | https://purl.org/wytchspace/ns/ap/1.0#PermanentAccessTokenScheme |
| Label        | Permanent Access Token Scheme |
| Description  | A token which does not expires after use. |
| Predicate    | [authorizationScheme](#authorizationscheme) |
| Comment      | The server which granted the token may expire it at any point. |

### WorldFullReason

| Term Name:   | WorldFullReason |
| ------------ | ----------- |
| URI          | https://purl.org/wytchspace/ns/ap/1.0#WorldFullReason |
| Label        | World Full Reason |
| Description  | The reson given when a session is full. |
| Predicate    | [reason](#reason) |

### InvalidAuthorizationReason

| Term Name:   | InvalidAuthorizationReason |
| ------------ | ----------- |
| URI          | https://purl.org/wytchspace/ns/ap/1.0#InvalidAuthorizationReason |
| Label        | World Full Reason |
| Description  | The reson given when the session is protected with an authorization code. |
| Predicate    | [reason](#reason) |

### NoAccessReason

| Term Name:   | NoAccessReason |
| ------------ | ----------- |
| URI          | https://purl.org/wytchspace/ns/ap/1.0#NoAccessReason |
| Label        | World Full Reason |
| Description  | The reson given when the actor does not have access to a session. |
| Predicate    | [reason](#reason) |

### TimeoutReason

| Term Name:   | TimeoutReason |
| ------------ | ----------- |
| URI          | https://purl.org/wytchspace/ns/ap/1.0#TimeoutReason |
| Label        | Timeout Reason |
| Description  | The reson given when something as timed out, usually the authorization token. |
| Predicate    | [reason](#reason) |

### CatEarsDecoration

| Term Name:   | CatEarsDecoration |
| ------------ | ----------- |
| URI          | https://purl.org/wytchspace/ns/ap/1.0#CatEarsDecoration |
| Label        | Cat Ears Decoration |
| Description  | Cat Ears are present on the icon. |
| Predicate    | [iconDecoration](#icondecoration) |
| Note         | inherits [misskey:isCat](https://misskey-hub.net/ns.html#iscat) |

### NyaaTextTransformation

| Term Name:   | NyaaTextTransformation |
| ------------ | ----------- |
| URI          | https://purl.org/wytchspace/ns/ap/1.0#NyaaTextTransformation |
| Label        | Nyaa Text Transformation |
| Description  | The text is transformed to appear to have "nya" text. |
| Predicate    | [textTransformation](#texttransformation) |
| Note         | inherits [misskey:isCat](https://misskey-hub.net/ns.html#iscat) |
| Algorithm    | replace `na -> nya`, `no -> nyo`, `morning -> mornyan`, `everyone -> everynyan` and equivalent localized variants. |

## Classes

TODO

### PersonalSpace

### RenderableAsset

### GameSession

### GameConnection