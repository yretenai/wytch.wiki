This page will describe the ActivityPub namespace contexts.

## Index of Terms

| Type        | List |
| ----------- | ----------- |
| Term        | [icon_context](#icon_context) [icon_license](#icon_license) [icon_decoration](#icon_decoration) [image_context](#image_context) [image_license](#image_license) [emoji_context](#emoji_context) [emoji_license](#emoji_license) |
| Elements    | [3dspace](#3dspace) |
| Classes     | [3DAsset](#3dasset) |

## Terms 

### icon_context

| Term Name:   | icon_context |
| ------------ | ----------- |
| URI          | http://ns.wytch.space/ap/1.0#icon_context |
| Label        | Avatar Context |
| Description  | Context for the actor icon, such as descriptive text |
| Comment      | Avatar Context should primarily be used for accessibility features and data |
| Type of Term | Property |
| Note         | n/a |

### icon_license

| Term Name:   | icon_license |
| ------------ | ----------- |
| URI          | http://ns.wytch.space/ap/1.0#icon_license |
| Label        | Avatar License |
| Description  | License for the actor icon, such as copyright and/or artist information |
| Comment      | The value MAY be a Literal or a URI |
| Type of Term | Property |
| Note         | n/a |

### icon_decoration

| Term Name:   | icon_decoration |
| ------------ | ----------- |
| URI          | http://ns.wytch.space/ap/1.0#icon_decoration |
| Label        | Avatar Decoration |
| Description  | Describes an enum used to determine the decoration set used for an actor icon |
| Comment      | Can be any literal but should be mapped to an enum such as `"FOX" | "CAT"` |
| Type of Term | Property |
| Note         | inherits [misskey:isCat](https://misskey-hub.net/ns.html#iscat) |

### image_context

| Term Name:   | image_context |
| ------------ | ----------- |
| URI          | http://ns.wytch.space/ap/1.0#image_context |
| Label        | Banner Context |
| Description  | Context for the actor image, such as descriptive text |
| Comment      | Banner Context should primarily be used for accessibility features and data |
| Type of Term | Property |
| Note         | n/a |

### image_license

| Term Name:   | image_license |
| ------------ | ----------- |
| URI          | http://ns.wytch.space/ap/1.0#image_license |
| Label        | Banner License |
| Description  | License for the actor image, such as copyright and/or artist information |
| Comment      | The value MAY be a Literal or a URI |
| Type of Term | Property |
| Note         | n/a |

### emoji_context 

| Term Name:   | emoji_context |
| ------------ | ----------- |
| URI          | http://ns.wytch.space/ap/1.0#emoji_context |
| Label        | Emoji Context |
| Description  | Context for the emoji, such as descriptive text |
| Comment      | Emoji Context should primarily be used for accessibility features and data |
| Type of Term | Property |
| Note         | Is only valid on [Emoji types](https://docs.joinmastodon.org/spec/activitypub/#Emoji) |

### emoji_license

| Term Name:   | emoji_license |
| ------------ | ----------- |
| URI          | http://ns.wytch.space/ap/1.0#emoji_license |
| Label        | Emoji License |
| Description  | License for an emoji, such as copyright and/or artist information |
| Comment      | The value MAY be a Literal or a URI |
| Type of Term | Property |
| Note         | Is only valid on [Emoji types](https://docs.joinmastodon.org/spec/activitypub/#Emoji) |