# GameSession
# THIS IS A DRAFT AND NOT FINAL

## Definitions

- _Lobby Server_ | `LOBBY`: The ActivityPub server acting as an authority on game sessions.
- _Game Client_ | `CLIENT`: The client which wishes to connect to the game session.
- _World Server_ | `WORLD`: The game server the game networking logic is operating on.
- Public Server | `PUBLIC`: A `WORLD` server which does not need prior authorization.
- Private Server | `PRIVATE`: A `WORLD` server which does need prior authorization.

## Initial Negotiation

### Requests to join World Servers

The CLIENT MUST request a new game session on the server-shared endpoint `wytch:world_lobby_interx`? or the per-game endpoint.

```json
{
    "@context": ["https://www.w3.org/ns/activitystreams", {
        "wytch": "https://purl.org/wytchspace/ns/ap/1.0#",
        "GameSession": "wytch:GameSession"
    }],
    "type": "Join",
    "actor": {
        "id": "https://ap.wytch.space/user/ada",
        "type": "Person",
        "name": "ada"
    },
    "object": {
        "id": "https://ap.wytch.space/game/nekotown/session/1",
        "type": "GameSession"
    }
}
```

The LOBBY MUST Then respond with EITHER an HTTP Error 404 or HTTP Error 200 indicating success state.

IF the WORLD is PUBLIC, and the conditions are met an `Invite` response is immediately provided.

```json
{
    "@context": ["https://www.w3.org/ns/activitystreams", {
        "wytch": "https://purl.org/wytchspace/ns/ap/1.0#",
        "authorization": {
            "@id": "wytch:authorization",
            "@type": "xsd:string",
        },
        "GameSession": "wytch:GameSession",
        "GameConnection": "wytch:GameConnection"
    }],
    "id": "https://ap.wytch.space/game/nekotown/invite/1",
    "type": "Invite",
    "actor": {
        "id": "https://ap.wytch.space/",
        "type": "Service",
        "name": "wytchspace"
    },
    "object": {
        "id": "wss://gs.nekotown1.wytch.space/world",
        "type": "GameConnection",
        "authorization": "some single use token"
    },
    "origin": {
        "id": "https://ap.wytch.space/user/ada",
        "type": "Person",
        "name": "ada"
    },
    "target": {
        "id": "https://ap.wytch.space/game/nekotown/session/1",
        "type": "GameSession"
    },
    "instrument": {
        "id": "https://ap.wytch.space/game/nekotown",
        "name": "nekotown"
    }
}
```

If the WORLD is PRIVATE, or any of the preconditions are not met (such as user is banned, or world is full) the LOBBY MUST respond with

```json
{
    "@context": ["https://www.w3.org/ns/activitystreams", {
        "wytch": "https://purl.org/wytchspace/ns/ap/1.0#",
        "server": {
            "@id": "wytch:server",
            "@type": "@id"
        },
        "authorization": {
            "@id": "wytch:authorization",
            "@type": "xsd:string",
        },
        "GameSession": "wytch:GameSession",
        "GameConnection": "wytch:GameConnection"
    }],
    "summary": "World is full",
    "id": "https://ap.wytch.space/game/nekotown/invite/1",
    "type": "TentativeReject",
    "actor": {
        "id": "https://ap.wytch.space/",
        "type": "Service",
        "name": "wytchspace"
    },
    "object": {
        "type": "Join",
        "actor": "https://ap.wytch.space/user/ada",
        "object": {
            "id": "https://ap.wytch.space/game/nekotown/session/1",
            "type": "GameSession"
        }
    }
}
```

If any of the preconditions are not met, the return type is `Reject` NOT `TentativeReject`.

If the response ise `TentativeReject` the LOBBY MAY deliver a proper `Invite` or `Reject` response (described below,) or MAY never respond at all, the CLIENT or home server SHOULD keep track of invite ids to further resolve the end state.

### Reject

The LOBBY MAY reject an invite by delivering the following message to the CLIENT's inbox.

```json
{
    "@context": ["https://www.w3.org/ns/activitystreams", {
        "wytch": "https://purl.org/wytchspace/ns/ap/1.0#",
        "GameSession": "wytch:GameSession"
    }],
    "type": "Reject",
    "actor": {
        "id": "https://ap.wytch.space/",
        "type": "Service",
        "name": "wytchspace"
    },
    "object": {
        "type": "Join",
        "actor": "https://ap.wytch.space/user/ada",
        "object": {
            "id": "https://ap.wytch.space/game/nekotown/session/1",
            "type": "GameSession"
        }
    }
}
```

### Inviting

An actor or service MAY pre-emptively invite, or accept a join request from a user to a game session by providing an `Invite` message (shown above), due to security and lifetime concerns the invite MUST NOT have a `GameConnection` object as the target, but instead the session.

```json
{
    "@context": ["https://www.w3.org/ns/activitystreams", {
        "wytch": "https://purl.org/wytchspace/ns/ap/1.0#",
        "GameSession": "wytch:GameSession"
    }],
    "id": "https://ap.wytch.space/game/nekotown/invite/1",
    "type": "Invite",
    "actor": {
        "id": "https://ap.wytch.space/user/ada",
        "type": "Person",
        "name": "ada"
    },
    "object": {
        "id": "https://ap.wytch.space/game/nekotown/session/1",
        "type": "GameSession"
    },
    "target": [
        {
            "id": "https://ap.wytch.space/user/navi",
            "type": "Person",
            "name": "anna"
        }
    ]
}
```

The CLIENT MUST submit a normative `Accept` (below) or `Reject` (above) response to game lobby as if it was a public lobby.

```json
{
    "@context": ["https://www.w3.org/ns/activitystreams", {
        "wytch": "https://purl.org/wytchspace/ns/ap/1.0#",
        "GameSession": "wytch:GameSession"
    }],
    "type": "Accept",
    "actor": {
        "id": "https://ap.wytch.space/user/ada",
        "type": "Person",
        "name": "ada"
    },
    "object": {
        "id": "https://ap.wytch.space/game/nekotown/session/1",
        "type": "GameSession"
    },
    "origin": {
        "id": "https://ap.wytch.space/game/nekotown/invite/1",
        "type": "Invite"
    }
}
```

At which point the LOBBY will respond with an `Invite` immediately.

## WORLD Authorization Track

TODO.

## WORLD Server Query

TODO.
