# cf-sub-agent-io-demo

Minimal public repro for `cloudflare/agents#1410`.

The worker demonstrates that calling `this.subAgent()` from an `agents` WebSocket `onMessage()` handler can fail during child facet initialization with:

```text
Cannot perform I/O on behalf of a different Durable Object. (I/O type: Native)
```

The same `spawnChild()` method is also exposed through an HTTP/RPC control route so the WebSocket-triggered failure can be compared with a non-WebSocket call path.

## Files

- `src/index.ts` — one parent agent, one child agent, and two routes.
- `wrangler.toml` — Worker and Durable Object configuration.

## Deploy

```bash
bun install
bun run deploy
```

## Reproduce

Replace the hostname if you deploy under a different Worker name.

```bash
bun -e '
const ws = new WebSocket("wss://<your-worker>.<your-subdomain>.workers.dev/ws?parent=ws-repro-" + Date.now());
ws.onmessage = (event) => console.log(event.data);
ws.onopen = () => ws.send("spawn child from websocket onMessage");
setTimeout(() => ws.close(), 10000);
'
```

Expected result: the `after-subAgent` message contains `ok: false` and the Native I/O error from `ParentAgent.subAgent()` / `_cf_initAsFacet`.

## Control Path

```bash
curl "https://<your-worker>.<your-subdomain>.workers.dev/http-spawn?parent=http-control-$(date +%s)"
```

This route calls the same `ParentAgent.spawnChild()` method without a WebSocket message handler.
