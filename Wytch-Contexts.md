This page will describe the ActivityPub namespace contexts.

## Index of Terms

| Type        | List |
| ----------- | ----------- |
| Term        | [avatar_context](#avatar_context) [avatar_license](#avatar_license) [avatar_decoration](#avatar_decoration) [banner_context](#banner_context) [banner_license](#banner_license) [emoji_context](#emoji_context) [emoji_license](#emoji_license) |
| Elements    | [3dspace](#3dspace) |
| Classes     | [3DAsset](#3dasset) |

## Terms 

### avatar_context

| Term Name:   | avatar_context |
| ------------ | ----------- |
| URI          | http://ns.wytch.space/ap/1.0#avatar_context |
| Label        | Avatar Context |
| Description  | Context for the actor avatar, such as descriptive text |
| Comment      | Avatar Context should primarily be used for accessibility features and data |
| Type of Term | Property |
| Note         | n/a |

### avatar_license

| Term Name:   | avatar_license |
| ------------ | ----------- |
| URI          | http://ns.wytch.space/ap/1.0#avatar_license |
| Label        | Avatar License |
| Description  | License for the actor avatar, such as copyright and/or artist information |
| Comment      | The value MAY be a Literal or a URI |
| Type of Term | Property |
| Note         | n/a |

### avatar_decoration

| Term Name:   | avatar_decoration |
| ------------ | ----------- |
| URI          | http://ns.wytch.space/ap/1.0#avatar_decoration |
| Label        | Avatar Decoration |
| Description  | Describes an enum used to determine the decoration set used for an actor avatar |
| Comment      | Can be any literal but should be mapped to an enum such as `"FOX" | "CAT"` |
| Type of Term | Property |
| Note         | inherits [misskey:isCat](https://misskey-hub.net/ns.html#iscat) |

### banner_context

| Term Name:   | banner_context |
| ------------ | ----------- |
| URI          | http://ns.wytch.space/ap/1.0#banner_context |
| Label        | Banner Context |
| Description  | Context for the actor banner, such as descriptive text |
| Comment      | Banner Context should primarily be used for accessibility features and data |
| Type of Term | Property |
| Note         | n/a |

### banner_license

| Term Name:   | banner_license |
| ------------ | ----------- |
| URI          | http://ns.wytch.space/ap/1.0#banner_license |
| Label        | Banner License |
| Description  | License for the actor banner, such as copyright and/or artist information |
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