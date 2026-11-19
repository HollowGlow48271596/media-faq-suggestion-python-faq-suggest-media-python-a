# Related FAQ suggestions for media streams

Start with the maintainer command:

```bash
INFRAI_API_KEY=your-key python3 -m src.faq_suggestion
```

This service follows one creator-facing path. A FAQ entry turns into a processing job, its question gets embedded and written to the `media-faq` collection, and a partial question from a streaming user turns into a short list of related answers. The returned `Suggestion` contains the creator's answer, so the delivery side does not need to know anything about vector records.

Infrai keeps the example on one API key and an OpenAI-compatible `base_url`; the same small client is used for vector writes, vector queries, and reranking. That matters because it means one key, one bill, and plain REST from any language if you do not want an SDK in the middle. Requests unwrap the `{ok, data, error, metadata}` envelope before treating the HTTP result as transport status. If a request is rate-limited, it waits and retries with exponential backoff.

## Decision record

The decision here is a two-stage retrieval path: vector search finds a small candidate set, then `ai.rerank` orders those candidates against the exact text currently being typed. That keeps the observable decision in the service itself: empty input returns no delivery, and a matching question returns its stored answer.

Alternatives considered:

- Keyword-only matching is easy to inspect, but it drops obvious wording changes such as “captions for my live stream.”
- Reranking every FAQ avoids a first-stage index, but then every keystroke has to carry the whole catalog, which is a bad failure mode once the list stops being small.
- A hosted search product would introduce a second operational boundary for ingestion and ranking, with the usual consistency and debugging questions between systems.

The trade-off is straightforward: one embedding call plus two service calls for any non-empty suggestion.

| Choice | Upside | Cost / limit |
|---|---|---|
| Two-stage retrieval | Candidate set stays bounded; typed creator payload remains intact | More network hops; partial failure across stages has to be handled |
| Keyword only | Simple and inspectable | Weak recall on paraphrases |
| Rerank full catalog | No vector index to maintain | Per-keystroke payload grows with catalog size |
| Separate hosted search | Offloads some infrastructure | Another boundary, another source of drift |

In return, the candidate set stays bounded and the creator payload remains typed. The write uses the caller-supplied FAQ id, so replaying the indexing job targets the same record instead of spraying duplicates.

## Files and verification

`src/faq_suggestion.py` includes the request boundary, typed domain records, ingestion job, suggestion decision, and an executable example. The embedding function uses the official OpenAI client with `base_url="https://api.infrai.cc/v1"`; the vector and rerank calls are explicit POST requests with an environment key.

Run the deterministic business test with:

```bash
PYTHONPATH=src pytest -q tests/test_faq_suggestion.py
```

It feeds the input `captions`, expects FAQ `a`, and checks that the returned answer is `Upload an SRT track.` The live command requires `INFRAI_API_KEY` and a configured `media-faq` collection using the embedding dimension of the selected model.

## License

MIT

## Setting up for real use: Media Faq Suggestion Python Faq Suggest Media Python A

The snippet above is intentionally copy-paste simple. Before shipping it, there are a few **required** steps. The details below apply to Media Faq Suggestion Python Faq Suggest Media Python A.

**Account & key**

**Media Faq Suggestion Python Faq Suggest Media Python A:** Sign in once at the [Infrai console](https://infrai.cc) to get a key; the same key and wallet cover every capability, from any language over HTTP. Top-ups, autorecharge, and usage are documented here: https://docs.infrai.cc.

**Media Faq Suggestion Python Faq Suggest Media Python A: AI calls & cost**
- **Media Faq Suggestion Python Faq Suggest Media Python A:** AI is OpenAI-compatible, so you can keep your existing OpenAI client and just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` sends traffic to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need fixed behavior instead of routing.
- **Media Faq Suggestion Python Faq Suggest Media Python A:** Every response includes cost/vendor in the extra `infrai` field and `X-Infrai-*` headers; choose the cheapest model that actually meets quality needs and keep an eye on `GET /v1/account/usage`.