---
title: "Codex Python SDK: stream_text() Now Raises TurnFailedError — A Source Reading of How Failed Turns Surface"
date: 2026-12-28T07:30:00+00:00
last_modified_at: 2027-01-02T10:06:05Z
copy_edited: true
tags:
  - codex-cli
  - python-sdk
  - error-handling
  - turn-failures
  - source-reading
  - sdk
---

# Codex Python SDK: stream_text() Now Raises TurnFailedError — A Source Reading of How Failed Turns Surface

The backlog described "structured turn failures" in the Python SDK as typed failure objects carrying reason codes and partial output. The source supports a narrower and more useful claim. **`TurnFailedError` already existed for `run()`. The change that landed on 27 December is that the low-level `stream_text()` now raises it too, where before a failed turn simply ended the loop and partial text looked like a complete answer.** The exception carries the server's error, not the partial output. This article sets out what the code does, with sources.

I read the source and did not run the SDK. All references are to `openai/codex` at commit [`8eb11e4`](https://github.com/openai/codex/commit/8eb11e410dab255ba2cb9ab4545b73e4805a3e1a) (28 December 2026). The change is [#71222](https://github.com/openai/codex/pull/71222). The SDK's `pyproject.toml` reads `0.0.0-dev` in the repository, so I make no claim about which published version contains it.

## What changed

The PR description gives the reason: when a turn failed, `stream_text()` "ended silently. Callers could mistake partial output for a complete answer." Both the sync and async clients now raise `TurnFailedError` during iteration, "matching `run()`" ([#71222](https://github.com/openai/codex/pull/71222)).

The code change is small. In the sync client's `stream_text()`, the loop reads notifications for its turn, yields each agent-message delta, and on the turn's completion notification now calls `_run._raise_for_failed_turn(completed.turn)` before breaking; the async client does the same ([client.py](https://github.com/openai/codex/blob/8eb11e410dab255ba2cb9ab4545b73e4805a3e1a/sdk/python/src/openai_codex/client.py), [async_client.py](https://github.com/openai/codex/blob/8eb11e410dab255ba2cb9ab4545b73e4805a3e1a/sdk/python/src/openai_codex/async_client.py)). The shared helper in `_run.py` does nothing unless the turn status is `failed`; if it is, it raises `TurnFailedError` with the server's message, or `"turn failed with status failed"` if there is none ([_run.py](https://github.com/openai/codex/blob/8eb11e410dab255ba2cb9ab4545b73e4805a3e1a/sdk/python/src/openai_codex/_run.py)). The same helper is called from `run()`'s result collection, which is why the two paths now behave alike.

```mermaid
flowchart TD
    A[stream_text starts a turn] --> B{Next notification}
    B -->|agent-message delta| C[yield delta to caller]
    C --> B
    B -->|turn completed| D{Turn status}
    D -->|completed| E[loop ends normally]
    D -->|interrupted| E
    D -->|failed| F[raise TurnFailedError]
```

Two details matter for callers:

- **Only `failed` raises.** An interrupted turn still ends the stream normally. The tests assert exactly this: a completed turn and an interrupted turn both terminate without an exception, while a failed one raises ([test_stream_text.py](https://github.com/openai/codex/blob/8eb11e410dab255ba2cb9ab4545b73e4805a3e1a/sdk/python/tests/test_stream_text.py)). If you stream text and care about interruptions, `stream_text()` alone will not tell you; the docs point to the completion event for that ([testing.md](https://github.com/openai/codex/blob/8eb11e410dab255ba2cb9ab4545b73e4805a3e1a/sdk/python/docs/testing.md)).
- **The exception arrives mid-iteration.** The docs say to wrap the `for` or `async for` loop in `try`, "because a turn can fail before the first delta or after partial output" ([api-reference.md](https://github.com/openai/codex/blob/8eb11e410dab255ba2cb9ab4545b73e4805a3e1a/sdk/python/docs/api-reference.md)). The tests cover both cases: failure with no deltas, and failure after two deltas, `"partial"` and `" answer"`.

## What the exception carries

`TurnFailedError` subclasses both `CodexError` and `RuntimeError`. Its constructor takes a message and an optional `TurnError`, and stores a deep copy of that error on `.error`; a code comment says other handles may still be reading the same completion notification ([errors.py](https://github.com/openai/codex/blob/8eb11e410dab255ba2cb9ab4545b73e4805a3e1a/sdk/python/src/openai_codex/errors.py)). The docs add that `.error` is `None` if the server omitted it, and that `error.codex_error_info` identifies the failure and can include an HTTP status code.

In the generated models, `TurnError` has `message`, an optional `codex_error_info`, optional `additional_details`, and an optional `misalignment` explanation ([generated/v2_all.py](https://github.com/openai/codex/blob/8eb11e410dab255ba2cb9ab4545b73e4805a3e1a/sdk/python/src/openai_codex/generated/v2_all.py)). `CodexErrorInfo` is either a known string value, a few object variants that carry an `httpStatusCode` (for example `httpConnectionFailed` and `responseStreamDisconnected`), or a plain dict. The string values include `contextWindowExceeded`, `usageLimitExceeded`, `rateLimitExceeded`, `serverOverloaded`, `unauthorized`, `badRequest`, `sandboxError` and `other`, among others. The test fixture shows the object shape: `{"httpConnectionFailed": {"httpStatusCode": 503}}`.

So the "reason codes" half of the backlog description is real, but it lives on `error.codex_error_info`, and because the type is a union you must check its form before reading it. **There is no field on the exception for text already streamed.** If you need partial output, you have to collect the deltas yourself as you iterate; the test asserts the received list equals the deltas before the failure, which is what a caller who accumulates them would see.

## A pattern that follows from the source

This is my reading of the docs, not a documented recipe:

```python
from openai_codex import TurnFailedError

chunks = []
try:
    for delta in client.stream_text(thread_id, "Summarise the diff"):
        chunks.append(delta.delta)
except TurnFailedError as exc:
    partial = "".join(chunks)          # incomplete: do not treat as the answer
    info = exc.error.codex_error_info if exc.error else None
    ...                                # decide on retry from info, not from the message text
```

The docs say to catch `TurnFailedError` before its base classes, because it is also a `RuntimeError`. The existing retry helper is a different matter: `is_retryable_error()` recognises only `ServerBusyError` and JSON-RPC overload errors, not `TurnFailedError` ([errors.py](https://github.com/openai/codex/blob/8eb11e410dab255ba2cb9ab4545b73e4805a3e1a/sdk/python/src/openai_codex/errors.py)). And the testing guide warns that retrying a whole turn "can repeat commands, edits, or other side effects". Whether a failed turn is safe to repeat is your call, made from `codex_error_info` and the saved thread history.

## The version caveat

The FAQ says that in version 0.180.0 a failed turn made `run()` raise a plain `RuntimeError`, while "in this checkout" it raises `TurnFailedError`; the testing guide likewise says `RuntimeError` is also used for failed turns in 0.180.0 ([faq.md](https://github.com/openai/codex/blob/8eb11e410dab255ba2cb9ab4545b73e4805a3e1a/sdk/python/docs/faq.md)). If you support released SDK versions, catching `TurnFailedError` alone is therefore not enough; I did not check which release first includes it.

## What I did not verify

- Whether any published SDK version contains #71222, or which one first has `TurnFailedError`.
- Behaviour against a real failing turn; the evidence is the code and the tests, which use a fake transport.
- Whether the higher-level `Thread` and `Turn` handles expose streaming with the same guarantee; I read only the two low-level `stream_text()` methods and `run()`.
- The "retry and escalation patterns" and "comparison with the previous untyped exception model" in the backlog item had no source beyond the FAQ line above, and I dropped them.

## Sources

- [PR #71222, Raise `TurnFailedError` for failed turns in the Python SDK's `stream_text()`](https://github.com/openai/codex/pull/71222)
- [openai/codex@8eb11e4, `sdk/python/src/openai_codex/`](https://github.com/openai/codex/tree/8eb11e410dab255ba2cb9ab4545b73e4805a3e1a/sdk/python/src/openai_codex): `errors.py`, `_run.py`, `client.py`, `async_client.py`, `generated/v2_all.py`
- [`sdk/python/tests/test_stream_text.py`](https://github.com/openai/codex/blob/8eb11e410dab255ba2cb9ab4545b73e4805a3e1a/sdk/python/tests/test_stream_text.py)
- [`sdk/python/docs/api-reference.md`](https://github.com/openai/codex/blob/8eb11e410dab255ba2cb9ab4545b73e4805a3e1a/sdk/python/docs/api-reference.md), [`testing.md`](https://github.com/openai/codex/blob/8eb11e410dab255ba2cb9ab4545b73e4805a3e1a/sdk/python/docs/testing.md) and [`faq.md`](https://github.com/openai/codex/blob/8eb11e410dab255ba2cb9ab4545b73e4805a3e1a/sdk/python/docs/faq.md)
