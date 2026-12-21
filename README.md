# httpsig-js

[![npm](https://img.shields.io/npm/v/httpsig-js)](https://www.npmjs.com/package/httpsig-js) [![minzip](https://img.shields.io/bundlephobia/minzip/httpsig-js)](https://bundlephobia.com/package/httpsig-js) [![zero dependencies](https://img.shields.io/badge/dependencies-0-brightgreen)](https://www.npmjs.com/package/httpsig-js?activeTab=dependencies)

HTTP Message Signatures ([RFC 9421](https://www.rfc-editor.org/rfc/rfc9421)) — sign and verify `fetch` Requests with WebCrypto. Zero dependencies.

This is the authentication primitive the **MCP authorization spec** and the emerging agent-to-agent HTTP auth drafts are standardizing on. If your agents call each other's APIs, this is how they prove who's asking.

```ts
import { sign, verify } from 'httpsig-js';

// Signer
const { privateKey, publicKey } = await crypto.subtle.generateKey(
  { name: 'ECDSA', namedCurve: 'P-256' }, true, ['sign', 'verify']
);

const req = new Request('https://api.example.com/v1/agents/run', {
  method: 'POST',
  headers: { 'content-type': 'application/json' },
  body: '{"task":"summarize"}',
});
const { signatureInput, signature } = await sign(req, privateKey, {
  components: ['@method', '@authority', '@path', 'content-digest'],
  keyid: 'agent-7',
});
req.headers.set('Signature-Input', signatureInput);
req.headers.set('Signature', signature);
await fetch(req);

// Verifier
const result = await verify(req, { publicKey });
// { ok: true, label: 'sig1', keyid: 'agent-7', params: {...} }
```

## How it compares

See [docs/COMPARISON.md](docs/COMPARISON.md) for an honest feature-by-feature
comparison against the other RFC 9421 implementations — including where
httpsig is *not* the right tool.

## What's covered

- **Derived components**: `@method`, `@authority`, `@scheme`, `@request-target`, `@path`, `@query`, `@query-param;name="x"`, `@target-uri`
- **Header components**: any header, lowercased, repeated fields combined per RFC
- **`content-digest`**: auto-computed on sign when covered; **re-verified against the actual body on verify** — a tampered body with a stale digest fails
- **Signature params**: `created`, `expires`, `nonce`, `alg`, `keyid`, `tag` with clock-skew checks
- **Anti-replay `maxAgeSec`**: verifier option bounding signature age even when the signer didn't set `expires` — without it a captured signature is replayable forever
- **Algorithms**: `ecdsa-p256-sha256` (ES256) and `ed25519` via WebCrypto — Node ≥ 20, browsers, Workers

## Honest limits

- Single-message signatures only — no replay caches. If you accept signatures across requests, use `maxAgeSec` to bound signature age, and add your own nonce/replay store for strict once-only semantics (the `nonce` param is there for it).
- `@status` (response signing) is parsed but response-side signing isn't implemented yet.
- Multiple signature labels are all verified; `ok:true` requires every label to pass.

## API

```ts
sign(request, privateKey, { components?, label?, keyid?, alg?, created?, expires?, nonce?, tag? })
  → { signatureInput, signature, signingString }

verify(request, { publicKey, skewSec?, maxAgeSec?, now? })
  → { ok:true, label, keyid, params } | { ok:false, label?, reason }
```

`publicKey` accepts a `CryptoKey`, `JsonWebKey`, raw bytes, or `{ key, alg }`.

Verify options:

- `skewSec` — clock-skew tolerance for `created`/`expires` checks (default 60s).
- `maxAgeSec` — maximum acceptable signature age, measured from `created`. **Strongly recommended** whenever you accept signatures across requests: a captured signature whose signer omitted `expires` is otherwise replayable forever. When set, verification fails if the signature is older than `maxAgeSec` seconds or has no `created` parameter.
- `now` — override the current time (testing).

## Install

```sh
npm install httpsig-js
```

## Related packages

- [x402-receipt](https://github.com/Kopachelli/x402-receipt) — x402 payment verification
- [effect-ledger](https://github.com/Kopachelli/effect-ledger) — exactly-once execution

All by the same author; zero dependencies, MIT.
