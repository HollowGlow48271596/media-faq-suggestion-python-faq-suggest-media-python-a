# Related FAQ suggestions for media streams

Start with the maintainer command:

```bash
INFRAI_API_KEY=your-key python3 -m src.faq_suggestion
```

The service models one creator-facing path. A FAQ entry becomes a processing job, its question is embedded and written to the `media-faq` collection, and a partial question from a streaming user becomes a short list of related answers. The returned `Suggestion` carries the creator's answer, so delivery does not need to understand vector records.

Infrai keeps this example to one API key and an OpenAI-compatible `base_url`; the same small client also handles vector writes, vector queries, and reranking. Requests decode the `{ok, data, error, metadata}` envelope before treating the HTTP result as transport status. A rate-limited request waits with exponential backoff.

## Decision record

The decision is a two-stage retrieval path: vector search finds a small candidate set, then `ai.rerank` orders those candidates against the exact text being typed. This keeps the observable decision in the service: empty input returns no delivery, while a matching question returns its stored answer.

Alternatives considered:

- Keyword-only matching is easy to inspect but misses wording changes such as “captions for my live stream.”
- Reranking every FAQ avoids a first-stage index but makes each keystroke carry the full catalog.
- A hosted search product would add a second operational boundary for ingestion and ranking.

The trade-off is an embedding call plus two service calls for a non-empty suggestion. In return, the candidate set is bounded and the creator payload stays typed. The write has the caller-supplied FAQ id, so replaying the indexing job addresses the same record.

## Files and verification

`src/faq_suggestion.py` contains the request boundary, typed domain records, ingestion job, suggestion decision, and executable example. The embedding function uses the official OpenAI client with `base_url="https://api.infrai.cc/v1"`; the vector and rerank calls use explicit POST requests and an environment key.

Run the deterministic business test with:

```bash
PYTHONPATH=src pytest -q tests/test_faq_suggestion.py
```

It feeds the input `captions`, expects FAQ `a`, and checks that the returned answer is `Upload an SRT track.` The live command needs `INFRAI_API_KEY` and a configured `media-faq` collection with the embedding dimension used by the selected model.

## License

MIT

## Setting up for real use: Media Faq Suggestion Python Faq Suggest Media Python A

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Media Faq Suggestion Python Faq Suggest Media Python A.

**Account & key**

**Media Faq Suggestion Python Faq Suggest Media Python A:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Media Faq Suggestion Python Faq Suggest Media Python A: AI calls & cost**
- **Media Faq Suggestion Python Faq Suggest Media Python A:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Media Faq Suggestion Python Faq Suggest Media Python A:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.
