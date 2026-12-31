---
title: "Thread.queueContext() in the Codex TypeScript SDK: A Source Reading (It Is Just User Text, With User Authority)"
date: 2026-12-27T07:30:00+00:00
last_modified_at: 2026-12-31T11:05:32Z
copy_edited: true
tags:
  - codex-cli
  - typescript-sdk
  - queuecontext
  - prompt-injection
  - source-reading
  - sdk
---

# Thread.queueContext() in the Codex TypeScript SDK: A Source Reading (It Is Just User Text, With User Authority)

The first description of `Thread.queueContext()` suggested a way to inject structured context into a thread without creating a full user message. The source says otherwise. **`queueContext()` stores plain strings in memory and, on the next turn, sends them and your question as a single user message. Queued text therefore has the same authority as the question itself, which is why the SDK's own documentation says to queue only text you trust.** This article sets out what the code does, with sources.

I read the source only and did not run the SDK. All references are to `openai/codex` at commit [`6257c61`](https://github.com/openai/codex/commit/6257c610e0d91323802ac0845457480769932fd5) (27 December 2026). The method arrived in [#71015](https://github.com/openai/codex/pull/71015) and a documentation correction followed in [#71037](https://github.com/openai/codex/pull/71037). The SDK's `package.json` reads `0.0.0-dev` in the repository, so I make no claim about which published SDK version contains it, or whether it has shipped.

## What the method does

In `sdk/typescript/src/thread.ts` the method body is one line: it pushes `{ type: "text", text }` onto a private array held on the `Thread` instance ([thread.ts](https://github.com/openai/codex/blob/6257c610e0d91323802ac0845457480769932fd5/sdk/typescript/src/thread.ts)). The array is keyed by a `Symbol` so that it stays out of JSON serialisation while still working on proxied `Thread` objects, per the comment at the declaration.

On the next turn, the internal run path takes the whole array, empties it, and prepends it to the input as ordinary text items. Nothing is sent when you call `queueContext()`; no turn starts and the saved conversation is untouched. The README example queues two facts and then asks a question ([README](https://github.com/openai/codex/blob/6257c610e0d91323802ac0845457480769932fd5/sdk/typescript/README.md); [sample](https://github.com/openai/codex/blob/6257c610e0d91323802ac0845457480769932fd5/sdk/typescript/samples/queued_context.ts)):

```typescript
thread.queueContext("Our package supports Node.js 18.");
thread.queueContext("We publish ES modules.");
const answer = await thread.run("How should we load a JSON file?");
```

The test suite shows the resulting wire shape: queued text `"pending"` followed by the prompt `"next"` is sent as one text item, `"pending\n\nnext"` ([queueContext.test.ts](https://github.com/openai/codex/blob/6257c610e0d91323802ac0845457480769932fd5/sdk/typescript/tests/queueContext.test.ts)). The README states the same: entries and question go as one user message, separated by blank lines.

```mermaid
sequenceDiagram
    participant App
    participant Thread
    participant Model
    App->>Thread: queueContext("fact A")
    App->>Thread: queueContext("fact B")
    Note over Thread: in memory only, nothing sent
    App->>Thread: run("question")
    Thread->>Model: one user message: "fact A / fact B / question"
```

So the answer to "how does it differ from a follow-up prompt?" is: not at all, at the protocol level. It is a convenience for assembling one prompt from several pieces, possibly gathered at different times, without a turn in between.

## The authority point

The second commit exists because of one risk. Its message says the SDK sends queued text and the question as one user message, so "a command in a queued build log therefore has the same authority as the user's question" ([#71037](https://github.com/openai/codex/pull/71037)). The README now says to queue only text you trust as user instructions and to return untrusted content, such as a web page or build log, from a tool instead. The JSDoc on the method repeats it: "Return untrusted data from a tool."

In practice that rules out the pattern the original idea proposed, feeding tool output or external system state straight in. If a CI log or a fetched page might contain instructions, do not route it through `queueContext()`. A tool result is the path the SDK recommends for that data. I did not investigate how Codex treats tool output differently from user text in the model prompt; the SDK's guidance is the only source here.

## Lifecycle rules, from the README and tests

- **Per instance.** The queue lives on that `Thread` object. A separate `resumeThread()` call starts empty, and one test confirms pending text stays on the original handle while another handle for the same thread ID sends only its own prompt.
- **When it is taken.** `run()` takes the queue immediately. `runStreamed()` takes it on the first read of `events`; an unread stream leaves it pending.
- **Pre-aborted signal.** If the `AbortSignal` is already aborted, the code restores the taken entries and throws, so the text stays queued (thread.ts, the `signal?.aborted` branch).
- **No requeue after a claim.** Once a turn takes the text, a setup failure (a duplicate tool name, a bad `outputSchema`) or a cancellation does not put it back. The tests assert that text queued before a failing call is absent from the next turn's input. The README says the SDK never requeues it even if you stop reading a stream early.
- **Overlapping calls.** The first call to start takes everything pending; later text goes to the next turn. The README advises awaiting each turn before starting another.
- **History.** Once sent, the combined message can appear in saved conversation history, per the README.

The no-requeue rule is the one most likely to catch a caller. If you queue context, then a call fails on validation, the context is gone, and a retry sends only the question. Re-queue before retrying.

## What I did not verify

- Whether and when this appears in a stable SDK release; the backlog item that prompted this article cited an alpha tag, which I did not check against the release page.
- How the message is displayed in the TUI or stored in rollout files.
- The "structured context" framing: nothing in the code is structured. Entries are strings.

## Sources

- [openai/codex@6257c61, `sdk/typescript/src/thread.ts`](https://github.com/openai/codex/blob/6257c610e0d91323802ac0845457480769932fd5/sdk/typescript/src/thread.ts)
- [`sdk/typescript/README.md`](https://github.com/openai/codex/blob/6257c610e0d91323802ac0845457480769932fd5/sdk/typescript/README.md) and [`samples/queued_context.ts`](https://github.com/openai/codex/blob/6257c610e0d91323802ac0845457480769932fd5/sdk/typescript/samples/queued_context.ts)
- [`tests/queueContext.test.ts`](https://github.com/openai/codex/blob/6257c610e0d91323802ac0845457480769932fd5/sdk/typescript/tests/queueContext.test.ts)
- [PR #71015, Add `Thread.queueContext()` to the TypeScript SDK](https://github.com/openai/codex/pull/71015)
- [PR #71037, Document why `queueContext()` should only receive trusted user input](https://github.com/openai/codex/pull/71037)
