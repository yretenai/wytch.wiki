This page will describe the ActivityPub namespace contexts.

V1: https://purl.org/wytchspace/ns/ap/1.0.jsonld

## Index of Terms

| Type        | List |
| ----------- | ----------- |
| Term        | [iconDecoration](#iconDecoration), [textTransformation](#textTransformation) |
| Classes     | [CatEarsDecoration](#CatEarsDecoration), [NyaaTextTransformation](#NyaaTextTransformation) |
| Elements    | [3dspace](#3dspace) |

## Terms 

### iconDecoration

| Term Name:   | iconDecoration |
| ------------ | ----------- |
| URI          | https://purl.org/wytchspace/ns/ap/1.0#iconDecoration|
| Label        | Icon Decoration |
| Description  | Describes an enum used to determine the decoration set used for an icon |
| Comment      | Can be any literal but should be mapped to an enum such as `"CatEarsDecoration"` |
| Type of Term | Property |
| Note         | inherits [misskey:isCat](https://misskey-hub.net/ns.html#iscat) as `"CatEarsDecoration"` |

### textTransformation

| Term Name:   | textTransformation |
| ------------ | ----------- |
| URI          | https://purl.org/wytchspace/ns/ap/1.0#textTransformation |
| Label        | Text Transformation |
| Description  | Describes an enum used to determine the text transformation used on the content |
| Comment      | Can be any literal but should be mapped to an enum such as `"NyaaTextTransformation"` |
| Type of Term | Property |
| Note         | inherits [misskey:isCat](https://misskey-hub.net/ns.html#iscat) as `"NyaaTextTransformation"` |