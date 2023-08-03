This page will describe the ActivityPub namespace contexts.

V1: https://raw.githubusercontent.com/yretenai/wytch/develop/context/1.0.jsonld

## Index of Terms

| Type        | List |
| ----------- | ----------- |
| Term        | [icon_decoration](#icon_decoration), [text_transformation](#text_transformation) |
| Classes     | [CatEarsDecoration](#CatEarsDecoration), [NyaaTextTransformation](#NyaaTextTransformation) |
| Elements    | [3dspace](#3dspace) |

## Terms 

### icon_decoration

| Term Name:   | icon_decoration |
| ------------ | ----------- |
| URI          | http://ns.wytch.space/ap/1.0#icon_decoration |
| Label        | Icon Decoration |
| Description  | Describes an enum used to determine the decoration set used for an icon |
| Comment      | Can be any literal but should be mapped to an enum such as `"CatEarsDecoration"` |
| Type of Term | Property |
| Note         | inherits [misskey:isCat](https://misskey-hub.net/ns.html#iscat) as `"CatEarsDecoration"` |

### text_transformation

| Term Name:   | text_transformation |
| ------------ | ----------- |
| URI          | http://ns.wytch.space/ap/1.0#text_transformation |
| Label        | Text Transformation |
| Description  | Describes an enum used to determine the text transformation used on the content |
| Comment      | Can be any literal but should be mapped to an enum such as `"NyaaTextTransformation"` |
| Type of Term | Property |
| Note         | inherits [misskey:isCat](https://misskey-hub.net/ns.html#iscat) as `"NyaaTextTransformation"` |