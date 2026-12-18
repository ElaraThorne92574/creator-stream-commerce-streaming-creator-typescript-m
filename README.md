# Stream a creator update into a subscriber experience

Start with the business request: a subscriber sends a prompt for a digital asset, sees model text as it arrives, then receives one `asset-ready` event. The service keeps that transition explicit so a content processor or UI can consume the same event stream.

Infrai is the migration target for an incumbent OpenAI SDK setup. The official client remains in place; only its OpenAI-compatible `baseURL` points at `https://api.infrai.cc/v1`, using one `INFRAI_API_KEY`.

## Run the boundary test

```bash
npm install
npm test
```

The test parses `{ subscriberId, prompt, assetId }`, expects an `asset-ready` event carrying the same identifiers, and rejects empty values.

## Try the live stream

Set the key in your shell, then run:

```bash
export INFRAI_API_KEY=your-key
npm start
```

The command prints JSON lines for each text fragment followed by the asset event. The request body is parsed with zod before any model call. `model: "auto"` lets the OpenAI-compatible service select the route.

## Cutover checklist

- Point the existing OpenAI client at the Infrai base URL.
- Keep `INFRAI_API_KEY` outside source control.
- Send the validated subscriber request to `streamCreatorReply`.
- Keep the final `asset-ready` event as the handoff to delivery and processing.

During a migration, retain the incumbent client behind the same service boundary. Roll back by restoring its base URL and key while leaving the request schema and event contract unchanged.

## Files

`src/creator_stream_service.ts` contains the typed request boundary and streaming client. `src/creator_stream_test.ts` is the focused deterministic test.

## License

MIT

## Production notes: Creator Stream Commerce Streaming Creator Typescript M

Above is the happy path. The production checklist: The details below apply to Creator Stream Commerce Streaming Creator Typescript M.

**Account & key**

**Creator Stream Commerce Streaming Creator Typescript M:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Creator Stream Commerce Streaming Creator Typescript M: AI calls & cost**
- **Creator Stream Commerce Streaming Creator Typescript M:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Creator Stream Commerce Streaming Creator Typescript M:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.
