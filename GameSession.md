# GameSession
# THIS IS A DRAFT AND NOT FINAL

## Definitions

- _Lobby Server_ | `LOBBY`: The ActivityPub server acting as an authority on game sessions.
- _Game Client_ | `CLIENT`: The client which wishes to connect to the game session.
- _World Server_ | `WORLD`: The game server the game networking logic is operating on.
- Public Server | `PUBLIC`: A `WORLD` server which does not need prior authorization.
- Private Server | `PRIVATE`: A `WORLD` server which does need prior authorization.

## Initial Negotiation

**The `Join` request or an invitation `Accept` request MUST have a valid `https://w3id.org/security#RsaSignature2017` digest.**

There are two routes for a CLIENT to join a WORLD server by sending a `Join` request to it.

If the WORLD is public, the LOBBY server will first do whatever pre-condition checks it seems fit and then immediately
respond with an `Invite` object which has the details for connecting to the server. 
If any precondition fails, it will immediately respond with a `Reject` message.

If the WORLD is not public, the LOBBY server will defer the response by responding with a `TentativeReject` message.

If the LOBBY server responds with an Reject object at any point, the invite chain is to be assummed a failure
and all messages can be safely deleted.

Following a `TentativeReject` reject, the LOBBY server or other clients may deliver `Accept` or `Reject`
with the relevant metadata to resume the `Join` request.

A LOBBY server MAY remember the outcome of an invite flow and short-circuit it on subsequent `Join` requests.

### Requests to join World Servers

The CLIENT MUST request a new game session on the server-shared endpoint `wytch:world_lobby_interx`?
or the per-game endpoint. The CLIENT MAY optionally provide an `authorization` term for passcode protected servers.

`IRIHashedPasscodeScheme` is a passcode hashing scheme that hashes a session passcode using SHA1 with the expanded actor IRI and a timestamp as the salt. (`accountIri + # + published::unixMiliseconds`) The `published` timestamp MUST NOT be longer than 5 minutes older than the request. 

The CLIENT MUST provide have a valid `https://w3id.org/security#RsaSignature2017` digest.


```json
{
    "@context": ["https://www.w3.org/ns/activitystreams", {
        "wytch": "https://purl.org/wytchspace/ns/ap/1.0#",
        "authorization": {
            "@id": "wytch:authorization",
            "@type": "xsd:string",
        },
        "authorizationScheme": {
            "@id": "wytch:authorizationScheme",
            "@type": "@id",
        },
        "IRIHashedPasscodeScheme": "wytch:IRIHashedPasscodeScheme",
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
        "type": "GameSession",
        "authorizationScheme": "IRIHashedPasscodeScheme",
        "authorization": "optional passcode",
    }
    "published": "2023-08-03T01:00:00"
}
```

The LOBBY MUST then respond with EITHER an HTTP Error 404 or HTTP Error 200 indicating success state.

IF the WORLD is PUBLIC, and the conditions are met an `Invite` response is immediately provided.

- `OneTimeAccessTokenScheme` is a token that expires after one use, a server MAY revoke it before use. 
- `PermanentAccessTokenScheme` is a token that does not expire after use, a server MAY revoke it at any time.

```json
{
    "@context": ["https://www.w3.org/ns/activitystreams", {
        "wytch": "https://purl.org/wytchspace/ns/ap/1.0#",
        "authorization": {
            "@id": "wytch:authorization",
            "@type": "xsd:string",
        },
        "authorizationScheme": {
            "@id": "wytch:authorizationScheme",
            "@type": "@id",
        },
        "OneTimeAccessTokenScheme": "wytch:OneTimeAccessTokenScheme",
        "PermanentAccessTokenScheme": "wytch:PermanentAccessTokenScheme",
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
        "authorizationScheme": "OneTimeAccessTokenScheme",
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

If the WORLD is PRIVATE, the LOBBY MUST respond with

```json
{
    "@context": ["https://www.w3.org/ns/activitystreams", {
        "wytch": "https://purl.org/wytchspace/ns/ap/1.0#",
        "reason": {
            "@id": "wytch:reason",
            "@type": "@id"
        },
        "GameSession": "wytch:GameSession",
        "GameConnection": "wytch:GameConnection",
        "InviteOnlyReason": "wytch:InviteOnlyReason",
    }],
    "id": "https://ap.wytch.space/game/nekotown/invite/1",
    "summary": "Session is Invite-only",
    "reason": "InviteOnlyReason",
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

If any of the preconditions are not met, the return type MUST BE `Reject` NOT `TentativeReject`:

```json
{
    "@context": ["https://www.w3.org/ns/activitystreams", {
        "wytch": "https://purl.org/wytchspace/ns/ap/1.0#",
        "authorization": {
            "@id": "wytch:authorization",
            "@type": "xsd:string",
        },
        "reason": {
            "@id": "wytch:reason",
            "@type": "@id"
        },
        "GameSession": "wytch:GameSession",
        "GameConnection": "wytch:GameConnection",
        "WorldFullReason": "wytch:WorldFullReason",
        "NoAccessReason": "wytch:NoAccessReason",
        "InvalidAuthorizationReason": "wytch:InvalidAuthorizationReason",
        "TimeoutReason": "wytch:TimeoutReason",
    }],
    "id": "https://ap.wytch.space/game/nekotown/invite/1",
    "summary": "Session is full",
    "reason": "WorldFullReason",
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

The LOBBY MUST provide a `reason` term when Rejecting or TentativeRejecting a request, there MAY be a human readable explanation in `summary`

If the response is `TentativeReject` the LOBBY MAY deliver a proper `Invite` or `Reject` response (described below,) 
or MAY never respond at all, the CLIENT or home server SHOULD keep track of invite ids to further resolve the end state.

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
        "id": "https://ap.wytch.space/game/nekotown/invite/1",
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

An actor or service MAY pre-emptively invite, or accept a join request from a user to a game session by providing an 
`Invite` message (shown above), due to security and lifetime concerns the invite MUST NOT have a `GameConnection` 
object as the target, but instead the session.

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
The CLIENT MUST provide have a valid `https://w3id.org/security#RsaSignature2017` digest.

```json
{
    "@context": ["https://www.w3.org/ns/activitystreams", {
        "wytch": "https://purl.org/wytchspace/ns/ap/1.0#",
        "GameSession": "wytch:GameSession"
    }],
    "type": "Accept",
    "actor": {
        "id": "https://ap.wytch.space/",
        "type": "Service",
        "name": "wytchspace"
    },
    "object": {
        "id": "https://ap.wytch.space/game/nekotown/session/1",
        "type": "GameSession"
    },
    "origin": {
        "id": "https://ap.wytch.space/game/nekotown/invite/1",
        "type": "Join",
        "actor": "https://ap.wytch.space/user/ada"
    }
}
```

At which point the LOBBY will respond with an `Invite` immediately.

## WORLD Authorization Track

TODO.

## WORLD Server Query

TODO.
