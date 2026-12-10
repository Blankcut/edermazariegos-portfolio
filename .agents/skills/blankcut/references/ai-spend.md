<!-- Managed by Blank Cut: written by `blankcut init` and refreshed by `blankcut sync`. Edits to this file are overwritten. -->

# AI spend — make the app report what its model calls cost

`blankcut spend --app <APP>` shows what the app's calls to AI models cost, per model and per day.
The figures are **estimates**: the token counts the app reported, priced at the providers' list
prices. They are not a bill.

An app has figures only when all three of these are true:

1. **Monitoring is on for the app**: `blankcut spend on --app <APP>`. It uses one of the monitored
   apps included for the organization, so turn it on when the person asks for it, not on your own.
   It needs a person's sign-in (`blankcut login`); the repo's CI key cannot change it.
2. **The app has been deployed since**, with `blankcut promote --app <APP>`. A new commit alone
   does not apply it.
3. **The app's code reports each model call.** Turning monitoring on does not add that. The rest
   of this guide is what that code must do.

Until all three hold, `blankcut spend` answers zero, and zero cannot tell "no calls" from "not
reporting yet".

## The two variables

When monitoring is on, a deploy puts two variables in the app's environment:

| Variable | Use |
|---|---|
| `PITOT_OTLP_ENDPOINT` | The full URL to send reports to. Use it exactly as given; do not add a path. |
| `PITOT_INGEST_TOKEN` | Sent with every report as `Authorization: Bearer <value>`. |

- **Read both from the environment at run time, and do nothing when either is absent or empty.**
  That is the normal state in local development, in tests, and whenever monitoring is off: no
  report, no warning, no error, and the model client behaves exactly as it would without this code.
- **Never declare either one in `.env.example`, and never set either with `blankcut secrets`.** The
  platform supplies them. `.env.example` lists the keys this app owns and gives values to; these
  are not the app's, and there is no value for you to set.
- **Treat the token as a secret.** Never log it, print it or put it in an error. Do not copy
  either value to a laptop, a CI job or another service: only the deployed app reports.

## What to send

One report for each model call, sent after the call has finished:

```
POST <PITOT_OTLP_ENDPOINT>
Content-Type: application/json
Authorization: Bearer <PITOT_INGEST_TOKEN>
```

The body is an OpenTelemetry trace export in JSON (OTLP/HTTP), with one span per call. Several
calls may share one request by putting several spans in `spans`.

```json
{
  "resourceSpans": [{
    "resource": { "attributes": [
      { "key": "service.name", "value": { "stringValue": "<APP>" } }
    ]},
    "scopeSpans": [{
      "scope": { "name": "model-calls" },
      "spans": [{
        "traceId": "5b8efff798038103d269b633813fc60c",
        "spanId": "eee19b7ec3c1b174",
        "name": "chat claude-haiku-4-5",
        "kind": 3,
        "startTimeUnixNano": "1795016000000000000",
        "endTimeUnixNano": "1795016002150000000",
        "attributes": [
          { "key": "gen_ai.operation.name", "value": { "stringValue": "chat" } },
          { "key": "gen_ai.provider.name", "value": { "stringValue": "anthropic" } },
          { "key": "gen_ai.request.model", "value": { "stringValue": "claude-haiku-4-5" } },
          { "key": "gen_ai.response.model", "value": { "stringValue": "claude-haiku-4-5" } },
          { "key": "gen_ai.usage.input_tokens", "value": { "intValue": "9500" } },
          { "key": "gen_ai.usage.output_tokens", "value": { "intValue": "310" } },
          { "key": "gen_ai.usage.cache_read.input_tokens", "value": { "intValue": "8000" } },
          { "key": "gen_ai.usage.cache_write.input_tokens", "value": { "intValue": "300" } },
          { "key": "blankcut.job_kind", "value": { "stringValue": "notice-review" } }
        ],
        "status": {}
      }]
    }]
  }]
}
```

What each part must be, for the call to be counted and priced:

| Field | Value |
|---|---|
| `traceId`, `spanId` | 32 and 16 lowercase hex characters, random for each call. |
| `kind` | `3`. |
| `startTimeUnixNano`, `endTimeUnixNano` | When the request was sent and when the response ended (for a stream, when the stream ended). Nanoseconds since the Unix epoch, as decimal **strings**. |
| `gen_ai.operation.name` | `chat` for a chat or messages call, `embeddings` for an embedding, `text_completion` or `generate_content` where that is the provider's API. Required. |
| `gen_ai.provider.name` | Who bills the call, by its OpenTelemetry name: `anthropic`, `openai`, `aws.bedrock`, `gcp.vertex_ai`, `gcp.gemini`, `azure.ai.openai`, `mistral`. Required. |
| `gen_ai.request.model` | The model the request named. Required. |
| `gen_ai.response.model` | The model the response names, when it names one. |
| `gen_ai.usage.input_tokens` | **Every** input token, the cached ones included. An integer, written as `{"intValue": "<digits>"}`. |
| `gen_ai.usage.output_tokens` | The output tokens. |
| `gen_ai.usage.cache_read.input_tokens` | Input tokens read from a cache, when the provider reports them. |
| `gen_ai.usage.cache_write.input_tokens` | Input tokens written to a cache, when the provider reports them. |
| `error.type` and `"status": {"code": 2}` | Only on a failed call: a short class such as `rate_limit_error`, `http_529` or `AbortError`. Never the error's message, which can quote the request. A successful call has `"status": {}` and no `error.type`. |
| `blankcut.job_kind` | Optional: the feature that made the call. See below. |

**Input tokens are where reporters go wrong**, because providers count them differently and the
report has one meaning:

- **Anthropic**: the API's `input_tokens` leaves cached tokens out. Report
  `input_tokens + cache_read_input_tokens + cache_creation_input_tokens` as
  `gen_ai.usage.input_tokens`, `cache_read_input_tokens` as the cache read count, and
  `cache_creation_input_tokens` as the cache write count. A stream reports usage at
  `message_start` and again, cumulatively, at `message_delta`: the later value wins.
- **OpenAI**: `prompt_tokens` (or `input_tokens`) already includes cached tokens. Report it as it
  is, and `prompt_tokens_details.cached_tokens` (or `input_tokens_details.cached_tokens`) as the
  cache read count. A streamed chat completion carries usage only when the request sets
  `stream_options.include_usage`.

**Report failed calls too**, with whatever usage the provider returned (often none). A call with
no token counts, or on a model with no list price, is still counted, and `blankcut spend` shows it
as a call that could not be priced.

**The feature label.** `blankcut.job_kind` names the feature that made the call, so the cost can
be told apart by feature: `notice-review`, `photo-check`, `search`. Its values must be a small
fixed set of names written in the code. Never an id, a user's or customer's name, a file name, or
anything taken from a request.

## What must never be sent

A report carries the provider, the model, the token counts, the timing, whether the call failed,
and the feature label. Nothing else:

- **No prompt, no system prompt, no completion**, in whole or in part.
- **No tool arguments and no tool results.**
- **No user, customer or account identifier**, and no request or session id that leads to one.
- **Nothing else from the content of a call**: no attached document or image, no file name, no
  error message.

Build the span from constants in your code and from identifiers in the provider's response (the
model name, the usage numbers, the error class). No string in it may come from the request body
or the response text. If the app already uses an OpenTelemetry SDK, an exporter may send these
spans only if it sends nothing else here: never point at this address an exporter that carries
the app's other traces, or an instrumentation that records message content.

Add a test that makes a call whose prompt and answer are recognisable strings and asserts that
neither appears anywhere in the body that would be sent.

## It must never break or slow the app

Reporting is extra. The model call, and the request it serves, must behave the same whether the
report succeeds, fails or hangs:

- **Send after the call, off the request path.** Do not await the report before returning the
  model's answer where the framework allows; a script that exits on its own may wait for pending
  reports, for a few seconds at most.
- **Read the response on a copy.** The caller's response, and its stream, are untouched.
- **A short timeout**: five seconds for the whole send.
- **Swallow every failure.** Nothing the reporting code does may throw into the caller.
- **A refused or failed report is dropped.** At most one retry, and only after a network error, a
  `429` or a `5xx`; the retry resends the same span, with the same `traceId` and `spanId`. Any
  other answer is not retried. No retry loop, and a bounded queue if you batch.
- **Log sparingly**: at most a fixed line with a count and an HTTP status, rate-limited. Never the
  endpoint, the token, a body or an error message.
- **In Next.js**, send the report with `node:http`/`node:https`, not the framework's `fetch`, so a
  report takes no part in request caching or in deciding whether a route is static.

## One wrapper, not one per call site

Report from the one place the model client is built, so every call site is covered and a new one
cannot forget:

- Most provider SDKs accept a custom `fetch`, HTTP client or transport. Wrap that once: let the
  request through unchanged, note the start time and the model, read the usage from a copy of the
  response when it ends, and queue the span.
- Export the client from that one module, and have every call site import it from there. The
  feature label is an argument to that constructor, not something each call assembles.
- When either variable is absent, return the plain client: no wrapper at all.

## Check that it worked

1. Merge the code, then deploy with `blankcut promote --app <APP>` and wait for
   `blankcut status --app <APP>` to show it live (`deploy.md`).
2. Make a real model call in the deployed app.
3. Run `blankcut spend --app <APP>`. The call appears within a minute or two, under its model.

If it still shows no calls: `blankcut spend status --app <APP>` says whether monitoring is on;
the deploy must have been started with `blankcut promote` after it was turned on; and the call
must have gone through the wrapped client. `blankcut spend` answering that the figures are
unavailable is not the same as zero: try again in a few minutes.
