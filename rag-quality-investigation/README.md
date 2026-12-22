# rag-quality-investigation

Separate retrieval failure from generation failure before changing the system. Trace a question through document preparation, search, context, and answer.

## Use it

- "Why does our RAG assistant cite the wrong policy for refunds?"
- "Investigate why these documents never appear in the top retrieved results."

## Inputs and access

A vector store or tracing connection can supply live retrieval records. Without it, provide sanitized documents, ranked chunks, and responses.

## What to provide

Problem questions, expected sources and answers, corpus snapshot, ingestion and chunking rules, retrieval configuration, ranked results, prompts, and generated responses.

## What you get

A failure trace across ingestion, retrieval, context, and answer stages, with a targeted fix.

## How to judge the result

The diagnosis identifies the first stage where relevant evidence is lost or misused.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
