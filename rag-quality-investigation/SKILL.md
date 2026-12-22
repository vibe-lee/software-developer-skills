---
name: rag-quality-investigation
description: Diagnose retrieval-augmented generation answer failures. Use when asked why a RAG system misses documents, cites wrong sources, hallucinates, or fails after corpus or embedding changes.
---

# rag-quality-investigation

Separate retrieval failure from generation failure before changing the system. Trace a question through document preparation, search, context, and answer.

## Inputs

Problem questions, expected sources and answers, corpus snapshot, ingestion and chunking rules, retrieval configuration, ranked results, prompts, and generated responses.

## Workflow

1. Reproduce the failing question against a known corpus and record retrieved chunks, ranks, filters, and final context.
2. Check whether the answer exists in the corpus and whether ingestion, parsing, access rules, or chunking made it retrievable.
3. If evidence was available but missed, inspect query construction, filters, embeddings, lexical search, reranking, and cutoff behavior one factor at a time.
4. If evidence reached the model, inspect context assembly, instructions, citation mapping, and answer behavior separately.
5. Change the smallest causal component and rerun a representative set, including access-control and no-answer cases.

## Decision checks

- Do not blame the model for content absent from the corpus or omitted by retrieval.
- A higher retrieval score is not proof of answer quality; measure both stages.
- Never bypass document permissions to improve recall.

## Safety rule

Preserve document access controls during retrieval experiments; improving recall must not expose restricted content.

## Output and connections

Return a stage-by-stage failure trace, cause or next experiment, fix, and evaluation results. Vector-store and tracing connections are optional; pasted retrieved chunks and responses suffice for an offline diagnosis. Do not expose restricted documents in examples.
