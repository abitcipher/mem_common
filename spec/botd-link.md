# The local link of a Mini App service's node

A Mini App's **service** is an ordinary application. It never handles MEM keys, bundles or
channels. A headless MEM node, `mem-botd`, runs on the same machine and does all of MEM; the
service talks to it over this link. Anyone may write a client for it (this file is under
CC BY 4.0, like the rest of `spec/`).

## Transport

- A WebSocket (RFC 6455) served by the node on a **loopback address** only (default
  `ws://127.0.0.1:4100/`).
- The opening handshake must carry `Authorization: Bearer <token>`; the token is the one the
  node was started with. Without it, or with another token, the node answers `401`.
- **One service at a time.** While a service is connected, another connection gets `409`.
- Text frames only, one JSON object (RFC 8259) per frame. Ping and pong frames are allowed.
  The node closes the link on binary frames, and frames or messages over 256 KiB are refused.
- When the link drops, the client reconnects. Requests that arrived meanwhile wait in the node
  and are handed over after the next `hello`.

## Messages

Every message is an object with a `type`.

### Node → service

`hello`, once after the handshake:

```json
{ "type": "hello", "card": "memcard0:…" }
```

`card` is the service's pairing card. It goes into the Mini App's package
(`mem-extpack pack --service-card`).

`request`, one per user request:

```json
{ "type": "request", "user": "<64 hex digits>", "id": "<32 hex digits>",
  "action": "count", "data": { "value": [] },
  "sent_at": 1792022400000, "age_ms": 600000, "received_at": 1792023000000 }
```

- `user`: the user's **persona** for this service: a separate identity that MEM makes for this
  Mini App only. It is never the user's MEM identity. Two services see different personas for
  the same person.
- `id`: the request's id, to quote in `in_reply_to`.
- `action`: one of the actions declared in the package.
- `data`: the request's data. On an honest phone it matched the action's JSON Schema before it
  was sent, but treat it as untrusted.
- `sent_at`, `age_ms`, `received_at` (integers, milliseconds; `sent_at` and `received_at` since
  the Unix epoch): when the request was made, as far as the node can tell. None of them is
  proof of when something happened on the phone:
  - `sent_at` is the time in the message's id, inside the signed payload: nobody on the way
    can change it, but it is read from the phone's clock, which the phone's owner may set to
    anything.
  - `age_ms` is how long the request travelled, as each hand that held it measured on its own
    clock (a wrong date on the phone does not change it). It is not signed: any hand that
    carried it could change it.
  - `received_at` is the node's own clock when the request arrived. The node may hold requests
    while the service is away, so it can be earlier than when the service gets them.

  A service that records when something happened should keep its own time as well, and
  check the phone's against `received_at − age_ms`.

`ok` and `error`, one per `update` the service sent, in order:

```json
{ "type": "ok", "ref": 7 }
{ "type": "error", "ref": 7, "reason": "bad user" }
```

`ref` echoes the update's `ref` and is absent when the update had none. `reason` is a short
text. These values are stable:

| `reason` | Meaning |
|---|---|
| `malformed` | Not JSON, or not an `update` (no `ref` is echoed then) |
| `bad user` | `user` is not 64 hex digits |
| `bad in_reply_to` | `in_reply_to` is not 32 hex digits |

Other reasons come from the node (for example an unknown persona, a body without a wire form,
or the daily push limit) and are meant for logs, not for matching.

### Service → node

`update`, an answer or a push:

```json
{ "type": "update", "user": "<64 hex digits>", "in_reply_to": "<32 hex digits>",
  "kind": "state", "body": { "counted": 12 }, "ref": 7 }
```

- `user`: the persona to send to.
- `in_reply_to`: the request this answers; leave it out for a **push**. A node sends at most 32
  pushes a day to each user.
- `kind`: `state` (merged into the Mini App screen's data; `body` must be an object) or `data`
  (delivered as is, for a web page).
- `body`: the content.
- `ref`: optional, any JSON value; echoed in the node's `ok` or `error`.

## Values

JSON exists only on this link; MEM's wire format is CBOR. Values that have no CBOR form there
are refused:

- **no floating-point numbers** (send integers: cents, tenths of a degree, …);
- at most **eight levels** of nesting;
- at most 1024 items in one list or object;
- an update's body at most 30 KiB once encoded; request data at most 16 KiB.

Text is UTF-8 and may contain any character, including control characters such as the GS
separator (U+001D) of GS1 element strings in scanned codes.
