# 07 - AI Interview Questions

> 90 questions from basic to system design, each with a clear model answer, plus a full guide to telling your onboarding-portal story. Practise out loud: read the question, answer it yourself, then compare.

---

## What you will learn

- How AI engineering interviews are structured and what interviewers look for.
- A repeatable framework for **AI system-design** questions.
- Model answers for **fundamentals**, **prompting and structured output**, **RAG**, **agents and MCP**, **evals and security**, **production**, **system design** and **behavioural/leadership** questions.
- How to tell your **onboarding-portal** story: a STAR story, a 2-minute architecture walkthrough, the hard problems and decisions, and answers to likely follow-ups.

## Table of contents

1. [How AI engineering interviews work](#1-how-ai-engineering-interviews-work)
2. [A framework for AI system-design questions](#2-a-framework-for-ai-system-design-questions)
3. [Fundamentals (Q1-Q14)](#3-fundamentals-q1-q14)
4. [Prompting, structured output and tool calling (Q15-Q26)](#4-prompting-structured-output-and-tool-calling-q15-q26)
5. [RAG (Q27-Q39)](#5-rag-q27-q39)
6. [Agents and MCP (Q40-Q50)](#6-agents-and-mcp-q40-q50)
7. [Evals, guardrails and security (Q51-Q62)](#7-evals-guardrails-and-security-q51-q62)
8. [Production (Q63-Q73)](#8-production-q63-q73)
9. [System design (Q74-Q83)](#9-system-design-q74-q83)
10. [Behavioural and leadership (Q84-Q90)](#10-behavioural-and-leadership-q84-q90)
11. [How to talk about your onboarding-portal project](#11-how-to-talk-about-your-onboarding-portal-project)
12. [Key takeaways](#key-takeaways)
13. [Rapid-fire practice](#rapid-fire-practice)

---

## 1. How AI engineering interviews work

Typical rounds for an applied AI engineer role:

| Round | What happens | What they look for |
|---|---|---|
| **Recruiter / hiring manager** | Background, motivation, a project story | Clear communication; real experience; why AI |
| **Coding** | Normal coding, sometimes with an LLM API (build a small extractor, a tool loop, a retrieval function) | Clean code; handling errors, validation, edge cases |
| **AI concepts** | Questions like sections 3-8 below | Depth beyond buzzwords; trade-offs; knowing failure modes |
| **System design** | "Design a RAG chatbot over policy documents", "Design an agent that..." | Structured thinking; evaluation; security; cost; realism |
| **Project deep dive** | Your onboarding portal, in detail | Ownership; decisions and why; what you would change |
| **Behavioural / leadership** | Conflict, influence, mentoring, ambiguity | Lead-level judgment; responsible AI mindset |

What distinguishes strong candidates:

1. **They talk about evaluation unprompted.** "How would I know it works?" comes early.
2. **They know failure modes**: hallucination, injection, leakage, cost spikes, rate limits.
3. **They choose the simplest design** and justify extra complexity.
4. **They keep deterministic things deterministic** (maths, rules, permissions in code).
5. **They have shipped something** and can talk about real trade-offs.

You have point 5. This folder gives you 1-4.

---

## 2. A framework for AI system-design questions

Use this structure for any "design an AI system" question. Say the steps out loud; interviewers value the structure as much as the answer.

```
 1. CLARIFY        Users, tasks, volume, latency, data sensitivity, accuracy bar, cost limits
 2. SUCCESS        How will we measure it? (eval set, metrics, business KPIs)
 3. SIMPLEST DESIGN  Single call? Workflow? RAG? Agent? Justify each step up.
 4. DATA           Sources, ingestion, parsing, chunking, indexing, freshness, tenancy, permissions
 5. MODEL LAYER    Prompting, structured output, tools, model choice and routing
 6. SAFETY         Guardrails, PII, injection, least privilege, human-in-the-loop, audit
 7. PRODUCTION     Latency, cost, rate limits, fallbacks, async, observability, deployment
 8. EVALUATION     Offline evals, CI gates, online monitoring, feedback loop
 9. ITERATION      Rollout plan, what you would build in v2, risks
```

Time budget for a 45-minute design interview: 5 minutes clarifying, 15 on the core design, 10 on safety and evaluation, 10 on production and scaling, 5 for questions and trade-offs.

---

## 3. Fundamentals (Q1-Q14)

**Q1. What is a large language model?**
A neural network, usually a transformer, trained on huge amounts of text to predict the next token. Through pre-training and later instruction and preference tuning, it learns to follow instructions, reason and use tools. It has no memory between calls and knows nothing after its training cutoff unless you provide it.

**Q2. What is a token and why does it matter?**
A word piece the model reads and writes. Cost, context limits and output limits are measured in tokens, latency depends mostly on output tokens, and tokenization explains weaknesses with letters and numbers. Different models use different tokenizers, so counts differ.

**Q3. Explain attention without maths.**
Each token looks at every other token and decides how relevant each is, then blends in their information. It's like people in a meeting each listening most to the colleagues relevant to their question. Many attention "heads" and layers build up a rich understanding of context.

**Q4. What are the training stages of a modern chat model?**
Pre-training on large text corpora for next-token prediction; supervised fine-tuning on instruction-response examples; then preference tuning such as RLHF, AI feedback or DPO, plus reinforcement learning on verifiable tasks for reasoning. As an engineer, I adapt it further with prompting, RAG, tools and occasionally fine-tuning.

**Q5. What is a context window and what are the practical limits of a big one?**
The maximum tokens per request, input plus output. Large windows still cost money per token, slow time to first token, and can reduce accuracy when the relevant fact is buried in the middle. Send relevant context, not all context.

**Q6. What does temperature do, and is it a reliability tool?**
It controls randomness when sampling tokens. It is not a reliability tool: even at zero, outputs vary slightly, and the newest Claude models don't accept sampling parameters at all. Reliability comes from clear instructions, schemas, validation, code for exact work and evals.

**Q7. Why do models hallucinate?**
They're trained to produce plausible continuations, not verified facts, with no built-in "I don't know". Rare facts are stored fuzzily, knowledge has a cutoff, and prompts can pressure them into answering.

**Q8. How do you reduce hallucinations?**
Retrieval to ground answers, explicit "not found" options, enums for closed sets, tools for facts and maths, citation verification in code, human review for high-stakes output, and faithfulness evals.

**Q9. What is an embedding?**
A vector representing the meaning of a text, so similar meanings are close together, like coordinates on a map of meaning. Used for semantic search, RAG, clustering, deduplication and similarity-based few-shot examples.

**Q10. What is a reasoning model and when should you use one?**
A model that reasons internally before answering, trained heavily with reinforcement learning. Use it for multi-step logic, complex code, planning and agentic tasks; not for simple extraction or latency-critical paths. Tune effort per route based on evals.

**Q11. Hosted model or open-weight model?**
Hosted models usually lead in quality and need no infrastructure, but data leaves your network under provider terms. Open-weight models give full control, fine-tuning and on-premise deployment, at the cost of GPU operations and usually lower quality on hard tasks. Cloud platforms like Bedrock are a middle ground.

**Q12. How do you choose a model for a feature?**
Define the quality bar, build an eval set from real cases, shortlist a model from each tier, measure quality, p95 latency and cost per completed task, consider context, capabilities and data terms, and pick the cheapest that meets the bar. Re-evaluate when models change.

**Q13. Can an LLM learn from a conversation?**
Not in its weights. Within a conversation, it uses what's in the context. Across conversations, any "learning" is your application storing information and supplying it later, or deliberately fine-tuning with curated data.

**Q14. What's the difference between an AI engineer and an ML engineer?**
An ML engineer trains and serves models. An AI engineer builds reliable product features on top of existing models: prompts, structured output, retrieval, tools, agents, evals, guardrails and production systems.

---

## 4. Prompting, structured output and tool calling (Q15-Q26)

**Q15. What makes a good system prompt?**
A clear role and goal, the domain context the model can't know, specific numbered instructions including edge cases and what to do instead of guessing, the output format, and the reasons behind important rules. Calm and specific beats shouting and repetition.

**Q16. Where does variable data go, and why?**
In the user message, wrapped in clear delimiters. The system prompt stays stable, which enables prompt caching and versioning, and keeping untrusted data separate from instructions reduces injection risk.

**Q17. How do you choose few-shot examples?**
Realistic, diverse and covering hard cases such as no match, ambiguity and conflicts; consistent with the rules; wrapped in tags. For large tasks, retrieve the most similar approved examples dynamically.

**Q18. Is chain-of-thought still useful?**
For models without built-in reasoning on multi-step tasks, yes. With reasoning models, ask for a clear final answer and tune effort instead. If you want visible reasoning, put it in a field before the answer fields so it actually informs the answer.

**Q19. How do you get reliable JSON from a model?**
Native structured output with a JSON schema, or strict tool schemas; design the schema with enums and nullable fields; then validate business rules in code; retry with specific errors up to a cap; escalate to a human after that.

**Q20. The output is schema-valid. Can you trust it?**
No. Schema validity is about shape. It can still choose the wrong field, reference something that doesn't exist, or be internally inconsistent. Business-rule validation and evals check meaning.

**Q21. Explain tool calling end to end.**
You send tools with names, descriptions and input schemas. The model returns a tool-use request with arguments. Your code validates the arguments, checks authorisation with the session's identity, runs the function, and returns a tool result linked by id, including errors. Repeat until the model finishes, with a step limit.

**Q22. Why return tool errors to the model instead of throwing?**
So it can recover: correct its arguments, try another tool, or explain the problem to the user. Thrown errors end the conversation with no chance to fix things.

**Q23. How do you stream an LLM response to a React app?**
The backend streams from the model SDK and forwards text deltas as Server-Sent Events. The frontend reads the response body with a reader, parses events and appends text to state. Abort upstream when the client disconnects, and validate the final message after the stream completes.

**Q24. What is prompt caching and how do you get good hit rates?**
Reusing the processed form of an identical request prefix, which cuts cost and time to first token. Keep tools and system prompt first and stable, variable content last, no timestamps or unstable serialisation in the prefix, and check cache-read token counts.

**Q25. How do you manage prompts in a team?**
In one module or folder as templates with ids and versions, reviewed in pull requests, tested with evals in CI, and logged with every call and output. A prompt store for runtime changes only with access control and eval gates.

**Q26. A prompt change fixed one case and broke others. How do you prevent that?**
An eval set covering the feature's cases, run in CI on every prompt change with a baseline and tolerances, critical slices requiring 100%, and one change at a time so the effect is clear.

---

## 5. RAG (Q27-Q39)

**Q27. What is RAG?**
Retrieval augmented generation: retrieve relevant passages from your documents and give them to the model with the question, instructing it to answer only from them with citations. Like turning a closed-book exam into an open-book one.

**Q28. Why not just fine-tune on the documents?**
Fine-tuning stores facts unreliably, can't cite sources, can't enforce per-user access, and needs retraining when documents change. RAG updates by re-indexing and supports citations and filtering.

**Q29. Walk through the RAG pipeline.**
Offline: ingest with metadata, parse to clean text, chunk by structure with heading paths, embed, index vectors, keywords and metadata. Online: rewrite the query if needed, hybrid retrieve with tenant and permission filters, rerank, generate with citations, verify citations, log.

**Q30. How do you decide chunk size?**
Start with structure-aware chunks of a few hundred tokens with small overlap and heading paths, then tune using retrieval metrics. Smaller chunks are precise but lose context; parent-child chunking gives precise matching with larger context in the prompt.

**Q31. How does vector search work at scale?**
Approximate nearest neighbour indexes like HNSW: a layered graph of vectors linked to near neighbours, searched greedily from sparse top layers to dense bottom layers. It trades a small loss in recall for large speed gains, tuned by parameters such as `ef_search`.

**Q32. Why hybrid search?**
Vectors capture meaning but miss exact tokens such as product codes, regulation ids and names. BM25 keyword search catches those. Fusing both, often with reciprocal rank fusion, beats either alone on business documents.

**Q33. What does a reranker add?**
It scores query and candidate together, which is more accurate than comparing separate embeddings, but slower. Retrieve many candidates quickly, rerank to the best few. This raises precision and reduces lost-in-the-middle effects.

**Q34. What are query rewriting and HyDE?**
Query rewriting turns conversational or vague questions into standalone search queries, which fixes follow-ups. HyDE embeds a hypothetical answer instead of the question, because answers look more like documents. Both cost extra calls, so use them when evals show gains.

**Q35. What is contextual retrieval?**
Prepending a short, model-written description of each chunk's place in its document before embedding and keyword indexing, so chunks like "the limit is 40%" become findable by product and topic. Done at ingest, made cheaper with prompt caching.

**Q36. How do you keep tenants isolated in RAG?**
Tenant id from the session, centralised retrieval code, database row-level security, tenant-aware caches, optional physical separation, document ACL filters, automated cross-tenant leak tests and audit logs of retrieved chunk ids.

**Q37. How do you evaluate retrieval and generation separately?**
Retrieval with recall@k, precision@k and MRR against labelled relevant passages. Generation with faithfulness, relevance, correctness, citation accuracy and no-answer behaviour via code checks, calibrated LLM judges and human review.

**Q38. Your RAG bot gives confident wrong answers. How do you debug it?**
Look at traces for failing questions: was the right chunk retrieved? If not, fix parsing, chunking, hybrid search, query rewriting or filters. If yes, fix the prompt, reduce and rerank context, enforce citations and add faithfulness checks. Add the cases to the eval set.

**Q39. When is RAG the wrong tool?**
For small stable corpora that fit in context (use caching instead), and for structured data questions like totals or balances, where SQL tools are correct and RAG retrieves text fragments.

---

## 6. Agents and MCP (Q40-Q50)

**Q40. What is an agent?**
A model in a loop with tools that decides its own next step, observes results and continues until done or a limit is hit.

**Q41. Workflow or agent: how do you decide?**
If the steps are known, use a workflow; code controls the flow and the model works inside steps. Use an agent only for genuinely open-ended parts where the value justifies cost and latency, the model is capable, and errors can be caught. My onboarding portal is a workflow by design.

**Q42. What are the main composition patterns?**
Prompt chaining with gates, routing, parallelisation by sectioning or voting, orchestrator-worker, and evaluator-optimizer. Plus the single agent loop with guardrails.

**Q43. How do you bound an agent?**
Step limits, token and cost budgets, wall-clock timeouts, repeated-call detection, clear stop guidance, compact tool outputs, approvals for side effects, and full traces.

**Q44. How does memory work for agents?**
Short-term memory is the context window, managed by trimming, summarising and clearing old tool results. Long-term memory is data you store and retrieve: user facts, past decisions, procedures, documents. It should be scoped, reviewed, versioned and expirable.

**Q45. How do you design human-in-the-loop?**
The model proposes, humans decide at defined points, the system constrains decisions with rules enforced on the server, attention goes to low-confidence and high-stakes items, maker-checker review for important outcomes, decisions saved with who and when, AI re-runs never erase human work, and everything is audited.

**Q46. How would you make a long-running agent durable?**
Use a durable workflow engine such as Temporal: model calls and tools as retried activities with recorded results, human approvals as signals with durable timeouts, idempotency keys on side effects. Or a database state machine with background jobs for simpler cases.

**Q47. What is MCP and why does it matter?**
The Model Context Protocol is an open standard for connecting AI hosts to tools, resources and prompts through servers over stdio or Streamable HTTP using JSON-RPC. Build a server once and any MCP-capable host can use it.

**Q48. Explain hosts, clients and servers in MCP.**
The host is the AI application with the model and UI. It runs one client per server connection. Servers expose tools the model calls, resources the application loads and prompts the user picks.

**Q49. What are the risks of MCP servers?**
Over-privileged credentials, untrusted third-party code, tool poisoning in descriptions, prompt injection through results, confused-deputy credential use, changing tool definitions and data exfiltration through combined tools. Treat each server like a public API.

**Q50. When would you use an agent framework instead of plain code?**
When you need features like graph orchestration, persistence, checkpointing and human interrupts, or a ready harness with built-in tools, and it fits your stack. For a regulated workflow with a few LLM steps, plain code is often clearer and easier to audit.


---

## 7. Evals, guardrails and security (Q51-Q62)

**Q51. How do you evaluate an LLM feature?**
Define success with stakeholders; build an eval set from real, anonymised cases including edge, negative, adversarial and high-stakes ones; score with code checks first, calibrated LLM judges for subjective qualities and humans for ground truth; track quality with cost and latency; read failures; run the set in CI with baselines; and monitor online signals, feeding failures back into the set.

**Q52. Precision or recall for an AI column-mapping feature in a regulated setting?**
Usually precision. A confident wrong mapping that slips through is worse than an unmapped column a human resolves. I'd track both, and route low-confidence cases to review.

**Q53. How do you build and trust an LLM-as-judge?**
One criterion per judge, binary or small scales with definitions, evidence before verdict, structured output, a strong pinned model, and calibration against human labels until agreement is close to human-human agreement. Mitigate position and verbosity bias.

**Q54. What is pairwise evaluation and why use it?**
A judge picks the better of two outputs instead of scoring each one. It's more consistent than absolute scores and is ideal for comparing a candidate prompt or model to the baseline. Randomise order to avoid position bias.

**Q55. How do you measure hallucination in a RAG system?**
Claim-level faithfulness checks against the retrieved sources, code checks that citations and numbers exist in sources, no-answer accuracy on unanswerable questions, and human review samples. Report hallucination rate per release.

**Q56. What are guardrails? Give examples.**
Checks outside the model. Input: auth, rate and size limits, PII redaction, injection screening, scope checks. Output: schema and business-rule validation, allow-lists, citation checks, PII leak scans, policy checks. Tools: least privilege, validation and approvals.

**Q57. Direct vs indirect prompt injection?**
Direct comes from the user's own message. Indirect comes from content the model reads, such as documents, uploaded files, web pages, emails or tool results, and is more dangerous because attackers don't need access to the app.

**Q58. How do you defend against indirect injection in an uploaded file?**
Treat file content as data: escape and delimit it; process it in a tool-less call with structured output only; validate results against allow-lists; never give the same agent both private-data access and outbound tools; require approvals for writes; and include injection cases in the eval set.

**Q59. How do you handle PII?**
Minimise first (samples, not files), detect with patterns, checksums, NER and column heuristics, mask by type or pseudonymise with a server-side map, scan outputs, never log raw PII, use provider terms without training and with limited retention, and measure redaction recall.

**Q60. How can data leak from an LLM application?**
Cross-tenant retrieval, tenant-blind caches, session mix-ups, system prompt extraction, tool-based exfiltration, rendered links and images, logs and traces, provider retention, fine-tuned memorisation and eval datasets.

**Q61. What does least privilege mean for an AI agent?**
Narrow, read-only-by-default tools using the session's identity with per-call authorisation and argument validation, allow-listed destinations, rate limits, approvals and idempotency for side effects, minimal credentials, audit logging and a kill switch.

**Q62. What does auditability mean for AI in fintech?**
Being able to show, for any output, who triggered it, when, with which model and prompt version, from which inputs, what validations ran, which human decided what and when, and the final outcome, in an append-only, privacy-safe log.

---

## 8. Production (Q63-Q73)

**Q63. How do you make an LLM feature feel fast?**
Stream text; show meaningful progress states; show partial results early; move long work to the background with notifications; and let users leave and resume. Underneath, shorten outputs, use smaller models or lower effort where possible, and cache.

**Q64. What are the biggest cost levers?**
Model routing, prompt caching, shorter outputs, less input through better retrieval, effort tuning, batch APIs for offline work, result caching and avoiding unnecessary calls with deterministic rules. Measure cost per completed task.

**Q65. How do you handle provider rate limits in a batch job?**
Throttle with a concurrency limiter matched to the limits, use a separate key or workspace, retry 429s with backoff and jitter honouring retry-after, spread work over time or use a batch API, and keep interactive traffic prioritised.

**Q66. How do you design timeouts?**
Per call type, sized from measured p99: short for extraction, longer streams with a time-to-first-token timeout for chat, minutes plus async for long analysis, and per-step plus overall limits for agents. Re-measure after model or prompt changes.

**Q67. What fallbacks would you design?**
A sibling model or another platform for the same model, a degraded feature such as search results without generated answers, cached results, a human queue, or a clear actionable failure message. Evaluate fallbacks and monitor how often they're used.

**Q68. How do you run multi-minute LLM tasks from a web app?**
Return 202 with a job id; a worker processes it from a queue with idempotency, progress updates and retries; the client polls or subscribes; failures go to a dead-letter queue with alerts; users can leave and come back.

**Q69. What would you put on an LLM operations dashboard?**
Requests, errors and 429s per model; p50/p95 latency and time to first token; tokens and cost per feature, tenant and task; cache hit rate; validation failures and repairs; refusals and guardrail triggers; fallback usage; user feedback and override rates.

**Q70. How do you roll out a new model?**
Run the full eval set, compare quality, latency, cost and token counts, read migration notes, adjust prompts, then shadow or canary behind a flag, monitor, and keep rollback ready. Pin versions in config and log them with outputs.

**Q71. Bedrock or the direct API?**
Bedrock for IAM, PrivateLink, regional control, CloudTrail and AWS procurement; the direct API for the newest models and features. Keep an internal gateway so switching is a config change, and decide per feature availability and compliance.

**Q72. Lambda or ECS for an AI service?**
ECS Fargate for streaming APIs, long-running and steady workloads; containers handle many concurrent I/O-bound requests without cold starts or a 15-minute cap. Lambda for event-driven jobs like document ingestion, queue workers and scheduled evals.

**Q73. When would you fine-tune?**
For a stable, narrow task where evals show prompting and RAG fall short on form or consistency, or where volume makes a small fine-tuned model much cheaper, with enough clean labelled data and a plan to maintain it. Never to add changing facts.

---

## 9. System design (Q74-Q83)

These answers are longer, following the framework in section 2. In an interview, draw the diagram while you talk.

### Q74. Design a RAG chatbot over a bank's policy documents.

**Clarify:** Users are bank staff (loan officers, operations). Corpus: a few thousand PDFs (credit policy, procedures, product guides), updated monthly. Multi-tenant? Assume one platform serving several banks. Latency: first token under ~2 seconds. Accuracy: answers must be correct and cited; "I don't know" is acceptable. Sensitive: internal documents; no customer PII expected but possible.

**Success:** Retrieval recall@5 above an agreed bar on a 150-question expert-labelled set; faithfulness above ~95% by a calibrated judge; no-answer accuracy above ~90%; zero cross-tenant leaks; user feedback and deflection of policy questions to the help desk.

**Design:**

```
 Ingest: S3 upload ─► Lambda/worker: parse (Textract for scans) ─► structure-aware chunks with heading
         paths + contextual descriptions ─► embed ─► Postgres+pgvector (RLS by tenant, ACL groups,
         effective dates, superseded flag) + full-text index

 Query:  React chat ─► API (auth: tenant + groups from session) ─► input guardrails (scope, size, PII)
         ─► query rewrite with chat history (small model) ─► hybrid retrieval (vector + BM25, RRF,
         filters: tenant via RLS, ACL, current versions) ─► rerank 40 → 6 ─► generate (mid-tier model,
         cached system prompt, sources in tags, cite [S#], NOT_FOUND option) ─► verify citations and
         numbers ─► stream to UI with clickable citations ─► log trace, tokens, cost, chunk ids
```

**Safety:** RLS and isolation tests; tenant-aware caches; sources marked as data; escaped content; no tools with side effects; output checks for "approval" language; audit log of question, user, chunk ids and model/prompt versions.

**Production:** Streaming over SSE from ECS Fargate; prompt caching of the system prompt; small model for rewriting; per-tenant budgets; retries and fallback model; observability with OpenTelemetry; ingestion as background jobs with content hashes.

**Evaluation:** Retrieval and answer evals in CI on every change to chunking, prompts or models; weekly sampled human review; thumbs down feeds new eval cases.

**V2:** Contextual retrieval tuning, per-product filters from query understanding, document-change alerts, and an analyst view of unanswered questions to find documentation gaps.

### Q75. How do you stop an agent from doing something harmful?

Defense in depth, assuming the model can be wrong or manipulated:

1. **Capability limits:** give only the tools needed; read-only by default; narrow tools instead of `run_sql` or `http_request`; never combine private data access with outbound communication in one agent.
2. **Identity and authorisation:** every tool uses the session's user and tenant and checks permissions per call; the model can't supply identity.
3. **Validation:** schemas, business rules and allow-lists on every argument; strict output schemas.
4. **Human approval:** for side effects, show a plain-language description and arguments; default to no action on timeout.
5. **Budgets:** step, token, time and rate limits; repeated-call detection.
6. **Idempotency and reversibility:** idempotency keys, drafts instead of sends, soft deletes.
7. **Injection defenses:** untrusted content as data, quarantine pattern, sanitised outputs.
8. **Observability and audit:** full traces of every decision and tool call; alerts on unusual patterns.
9. **Evals and red-teaming:** adversarial scenarios in CI, measured attack success rate.
10. **Kill switch:** feature flags to disable tools or the agent instantly.

### Q76. How do you evaluate an LLM feature end to end? (design version)

Start with the decision the feature supports and agree success criteria with the business. Build an eval set from real cases with tags and expected outputs or rubrics, including edge, negative, adversarial and high-stakes slices. Choose scorers per criterion: exact match and rules in code, calibrated LLM judges for faithfulness or tone, pairwise for comparing versions, human review for calibration and sign-off. Run a smoke subset on every relevant PR and the full set nightly with baselines and tolerances; gate releases. Track quality alongside cost and latency. In production, monitor validation failures, overrides, feedback, review outcomes and sampled judge scores; turn failures into new cases. Report results per slice, not only averages.

### Q77. Design an AI service that maps bank file columns to a standard data layout.

(This is your project, generalised. Use it to show depth.)

**Clarify:** Inputs are CSV or fixed-width files with hundreds of thousands of rows and 30-300 columns; a standard layout with required and optional fields and coded values; members are bank operations staff; analysts review submissions; files contain PII.

**Design:**
1. **Upload and parse** with chunked uploads to S3; detect delimiter, header and encoding (code first, model only for ambiguous structure).
2. **Profile columns in code:** types, null rates, distinct counts, patterns, and a few **masked samples** per column. Never send full files.
3. **Load the layout rules** for the dataset: versioned, read once per version under a lock, pinned per onboarding.
4. **Map columns** with structured output: field from an enum of layout fields or null, confidence, reason. Dynamic few-shot from the bank's previously approved mappings.
5. **Validate mappings in code:** no duplicates, required fields present, samples fit field types; flag "wrong mapping" when samples contradict the field.
6. **Map coded values** per column-field pair (bank codes to standard codes), cached per session.
7. **Validate data quality** with model-found findings plus deterministic scoring in code (quality score, passing/warning/blocking fields, gap analysis).
8. **Human resolution** of findings with constrained choices, then **analyst QA** with agree/disagree and approve/return.
9. **Save the approved mapping** as a reusable, versioned mapping for the next file.

**Safety and privacy:** masked samples; PII-gate handling; audit events with ids and counts only; tenant isolation; feature flag.

**Evaluation:** a library of anonymised files with expected mappings; precision-weighted metrics; required-field slice at 100%; analyst disagreements as new cases.

### Q78. Design a document extraction pipeline for loan applications.

Ingest PDFs and images to S3; classify document type with a small model (bank statement, tax return, ID); OCR scans with Textract; extract per type with structured output schemas (amounts, dates, names, account numbers as nullable fields with source page references); validate in code (totals add up, dates plausible, cross-document consistency such as name matching); compute ratios in code, not the model; route low-confidence or inconsistent fields to a human review queue showing the source snippet next to each value; store extractions with model and prompt versions; audit everything. Evaluate per field with exact match on a labelled set and track straight-through-processing rate versus error rate. Redact data not needed downstream, and keep credit decisions in validated, deterministic models with human oversight.

### Q79. Design a customer-support assistant for a fintech app.

Route messages with a small model: FAQ/policy (RAG over help articles), account-specific (authenticated, read-only tools like `get_recent_transactions` scoped to the logged-in customer), actions (card freeze, dispute) handled by existing secure flows with confirmation, and out of scope or sensitive (complaints, fraud, hardship) handed to humans. Guardrails: no financial advice, no promises, PII handling, injection defenses on any user-provided content. Streaming UI with citations; handoff to agents with the conversation summary. Evaluate deflection rate, correctness on a labelled set, escalation appropriateness, customer satisfaction and complaint rates. Log for audit and regulatory complaint handling.

### Q80. Design text-to-SQL for analysts over a loans warehouse, safely.

The model sees schema descriptions for an allow-listed set of views, plus example questions and queries (dynamic few-shot). It generates SQL as structured output. Code parses the SQL and allows only `SELECT` on allowed views, adds row-level security and limits, and runs it with a read-only user, statement timeout and row cap. Results are summarised by the model with the SQL shown to the analyst for transparency. Evaluate by execution accuracy: run generated and reference queries and compare results on a labelled set. Log queries for audit. For high-stakes reports, the analyst reviews the SQL before trusting the number.

### Q81. Design a multi-tenant AI platform for several internal teams. How do you control cost?

A shared LLM gateway service with per-team API keys, model allow-lists, routing, retries, fallbacks and caching; token and cost accounting per team, feature and tenant; budgets with soft alerts and hard limits; dashboards; prompt caching guidance; batch endpoints for offline work; and a model catalogue with eval results so teams choose the cheapest adequate model. Central observability with redaction, and central guardrail services for PII and injection screening.

### Q82. Design an analyst copilot for reviewing onboarding submissions.

Inside the analyst review screen, a read-only assistant that summarises the submission (mapping changes versus the bank's previous mapping, findings and member decisions, notes), highlights unusual decisions (for example many "known gap" choices on a required-adjacent field), and answers questions with citations to the submission's data and the layout rules. Tools are read-only and scoped to the onboarding the analyst is reviewing. The analyst still makes every agree/disagree and approve/return decision. Evaluate with past reviews: does the copilot flag the decisions analysts disagreed with? Log usage and keep it behind a flag.

### Q83. How would you migrate a production feature from one model to another?

Inventory everything that depends on the model (prompts, parameters, parsing, token budgets); read the new model's migration notes for API differences; run the full eval set and compare per slice, including latency, cost and token counts; tune prompts (newer models often need less prescriptive prompting); shadow on real traffic; canary by tenant behind a flag; monitor validation failures, overrides and cost; keep the old model as fallback until the deprecation date; and update the system card.

---

## 10. Behavioural and leadership (Q84-Q90)

**Q84. Tell me about a time an AI feature failed in production.**
Use a real example. A good one from your project: the AI platform introduced a PII safety gate, and onboardings with SSN columns started failing at every step. Describe how you diagnosed it (the exact reply text), designed the retry-without-attachment fallback, verified it across all four steps, added a clear message for the double-block case, and what you learned (provider behaviour can change; design for graceful degradation; test the fallback path).

**Q85. How do you convince stakeholders that an AI feature is good enough?**
With evidence they understand: an eval set built with domain experts, results per slice including the high-stakes ones, examples of failures and how they're caught (validation, human review), the human oversight design, and a staged rollout with metrics. I avoid promising perfection; I show how errors are contained.

**Q86. How would you introduce AI engineering practices to your team?**
Shared standards: prompts in one place with versions, structured output with validation, eval sets in CI for AI changes, guardrail and PII rules, cost logging, a review checklist for AI pull requests, and a small internal library for the gateway. Start with one feature, show the benefit, then generalise. Pair with team members on their first AI feature.

**Q87. A product manager wants an autonomous agent for a regulated process. What do you say?**
I'd start from the outcome they want and the risk of errors. Usually I'd propose a workflow with AI at specific steps and human approval where decisions matter, then show where an agent could safely help inside a step. I'd back this with evals and a pilot, not just opinion.

**Q88. How do you handle disagreement about whether to use an LLM at all?**
Agree on the problem and success metric, then compare options on evidence: a rules-based baseline, a small model, an LLM. Prototype quickly, evaluate on the same cases, and include cost, latency and risk. Sometimes the answer is rules; in my project, scoring stayed deterministic for that reason.

**Q89. How do you keep up with a field that changes monthly?**
Follow provider release notes and migration guides, a few trusted engineering blogs, and re-run evals when models change. I focus on durable concepts (evaluation, retrieval, structured output, security) and treat frameworks and model versions as replaceable.

**Q90. What would you do in your first 90 days as an AI engineer here?**
Learn the domain and current AI usage; set up evaluation for the most important AI feature; add observability of tokens, cost and quality; fix the top reliability or security gap; ship one meaningful improvement with measured results; and propose standards for prompts, evals and guardrails.


---

## 11. How to talk about your onboarding-portal project

This is your strongest interview asset. Most candidates have tutorials; you have a shipped AI product in a regulated domain. Prepare it as carefully as you would a system-design answer.

**A note on confidentiality:** describe the problem, your design and your decisions. Do not share client names, internal data, credentials or proprietary rules. "A fintech platform that collects commercial credit data from banks" is enough context.

### 11.1 The one-sentence version

> "I led the build of an AI-assisted onboarding portal where banks upload portfolio files and an LLM agent detects the file structure, maps their columns and codes to our standard data layout, and checks data quality; my work was making that reliable, auditable and safe, with structured parsing of the model's replies, versioned rules, deterministic scoring and a two-level human review."

### 11.2 The STAR story

**Situation**
- Our platform collects commercial credit data from member banks in a standard data layout.
- Onboarding a new bank's data was slow and manual: every bank's export has different column names, formats and code values. Analysts and members went back and forth for weeks (use your real number if you have one: "[N] weeks on average").
- The company had access to an external AI platform (an LLM agent service, called over HTTP) that could read files and answer questions about them.

**Task**
- As the engineering lead on the feature, I owned the design and delivery of a self-service onboarding wizard that used the AI platform to do the heavy lifting, while keeping the process accurate, auditable and safe for bank data.
- Constraints: personal data in files; a regulated, examined business; members must stay responsible for their data; analysts must be able to review every decision.

**Action** (pick 3-4 to tell in detail, depending on the interviewer)
1. **Workflow design:** a fixed sequence (Upload, Detect, File Mapping, Validate, Resolve, Submit, then analyst QA) with the AI used inside specific steps. Every step's result saved, so users can leave and resume.
2. **Reliable AI outputs:** all prompts in one place; a reply reader that parses the model's free-text replies into typed results; per-field checks on each reply; sanity checks such as rejecting a rules list with less than half the fields of the previous version as a cut-off answer.
3. **Versioned rules with concurrency control:** the AI reads the official mapping document into a versioned rule set per dataset, once, under a SQL application lock, so concurrent onboardings don't all ask the model; each onboarding pins its version; a changed document creates a new version, and open onboardings can move to it explicitly.
4. **Deterministic scoring:** the AI finds issues; our server computes the quality score, passing/warning/blocking fields and gap analysis, so numbers are exact and explainable.
5. **Safety-gate handling:** when the AI platform introduced a PII gate that blocked messages carrying files with personal data, I designed a retry on the same thread without the attachment, which made the model answer with redacted values; verified it on every AI step; and gave members a clear instruction if the retry was blocked too.
6. **Human-in-the-loop:** members resolve each finding with constrained choices (exclude records, re-upload, drop a value, known gap with a note), enforced by the same rules on server and client; decisions saved as made, with who and when, and carried over when validation re-runs; then analysts agree or disagree with each decision and approve or return with notes.
7. **Audit and privacy:** an event row for every activity; payloads with ids and counts only, never file data; feature flag to disable the whole feature.

**Result**
- Use real outcomes. Examples of what to measure and say (fill in your own numbers; do not invent them):
  - "Onboarding time dropped from [X weeks] to [Y days] for the pilot banks."
  - "[Z]% of columns were auto-matched and accepted without change."
  - "Analysts review decisions in one screen instead of email threads."
  - "No PII in logs; full audit trail for every submission."
- If you don't have hard numbers, say what you observed and what you would measure: "We didn't have a formal baseline, so for the next phase I proposed tracking auto-match acceptance rate and analyst disagreement rate."

**Reflection** (interviewers love this)
- "The model was the easy part. The work was in making its output trustworthy: validation, versioning, human review and audit."
- "If I did it again, I'd build a formal eval set of anonymised bank files from day one and run it on every prompt change, and I'd log token usage and cost per onboarding."

### 11.3 The 2-minute architecture walkthrough

Practise drawing this while talking.

```
 ┌──────────────────────────────────────────────────────────────────────────────┐
 │ React wizard (TypeScript): Upload → Detect → File Mapping (4 tabs) →          │
 │ Validate (quality report) → Resolve (decisions) → Submit → Status             │
 │ Analyst review screens: agree/disagree per decision; approve or return        │
 └───────────────────────────────┬──────────────────────────────────────────────┘
                                 │ REST (feature-flagged, access-checked)
 ┌───────────────────────────────▼──────────────────────────────────────────────┐
 │ ASP.NET Core API: one Onboarding controller, per-onboarding routes            │
 │ Services: session (load/save/resume, access, activity log) · file (chunked    │
 │ upload, detect) · mapping · value mapping · review · layout (rules) · chat    │
 │ Prompts in one class · reply reader (structured parsing + checks)             │
 │ Deterministic quality report + status timeline (unit-tested)                  │
 └──────────┬─────────────────────────────┬─────────────────────────┬───────────┘
            │ HTTP (180 s timeout,         │ EF Core                 │ S3
            │ safety-gate retry)           ▼                         ▼
 ┌──────────▼──────────┐   ┌────────────────────────────────┐   ┌──────────────┐
 │ External AI platform │   │ SQL Server: onboarding session │   │ Uploaded     │
 │ (LLM agent, threads, │   │ (scalar columns + JSON state + │   │ files        │
 │ file attachments)    │   │ row version), event history,   │   └──────────────┘
 └──────────────────────┘   │ versioned layouts + fields,    │
                            │ reusable mappings (versioned)  │
                            └────────────────────────────────┘
```

**Script (about 2 minutes):**

> "Banks upload a portfolio file through a React wizard. The backend is ASP.NET Core with SQL Server. Each onboarding is one row with a JSON state holding every step's result and a row version for concurrency, so users can leave and resume anywhere.
>
> The AI is an external LLM agent platform we call over HTTP. We use it at four points: detecting the file's structure, mapping columns to our layout, mapping coded values, and validating data quality. All prompts live in one class, and every reply goes through a reply reader that parses it into typed results and checks each field, because the platform returns text, not guaranteed JSON.
>
> The layout rules themselves come from the AI reading our official mapping document. We store them as versioned rules per dataset, read once under a SQL application lock, and each onboarding pins its version so results are reproducible.
>
> Validation findings come from the AI, but the quality score and gap analysis are computed by our code, so they're exact. Then members resolve every finding with a constrained set of choices, and an analyst reviews each decision before approval. Every activity is logged as an event with ids and counts only, so we have a full audit trail without storing file data in logs."

### 11.4 The hard problems and decisions

Prepare each as a mini-story: problem, options, decision, trade-off.

**1. The PII safety gate**
- *Problem:* The AI platform added a safety gate. When a file contained personal data such as an SSN column, every message with the file's attachment was blocked with a fixed reply. Onboardings stopped at the first AI step.
- *Options:* (a) strip PII columns before upload; (b) ask the platform team to relax the gate; (c) find a path that keeps the gate's protection.
- *Decision:* Detect the block reply, then ask once more on the same thread with a prompt that has no attachment line. The platform then answered with the excluded values shown as `[REDACTED]`. Verified on Detect, File Mapping, Map Values and Validate. If the second message is also blocked, tell the member exactly which kind of columns to remove.
- *Why:* We kept the safety control intact (no bypass), kept the member moving, and made the failure case actionable.
- *Lesson:* Provider guardrails are part of the system. Design graceful degradation and test the fallback path like the main path.

**2. Keeping the model's mapping consistent**
- *Problem:* LLM outputs vary between runs; the same file could get slightly different mappings or findings. Members and analysts need stable, explainable results.
- *Decisions:*
  - Rules as **versioned data**, read once and pinned, so every onboarding is evaluated against a fixed rule set.
  - **Closed sets**: mappings must use known layout fields; the server checks them.
  - **Per-field reply checks** and prompt rules to cut variance at the source.
  - **One finding per column** when the model flags a column as holding another field's data (`wrongMapping`), and the gap analysis doesn't count that field as present, so contradictory claims don't both survive.
  - **Deterministic scoring** in code.
  - **Human decisions carried across re-validation** (matched by column, field and rule), so a re-run doesn't erase work.
- *Lesson:* Constrain what the model can say, validate what it does say, and keep anything numeric or rule-based in code.

**3. Human-in-the-loop that people actually use**
- *Problem:* Reviewing every column and finding is tedious; members might click through.
- *Decisions:* Tabs that direct attention (Auto-Matched, Need Review, Unmapped, Required fields); a searchable column picker with samples, current field and mismatch hints; confirmation before stealing a column from another field; constrained decision options per finding type; immediate saves; escape hatches (re-upload for the same onboarding, Contact SBFE with context but no member data).
- *Lesson:* HITL quality is mostly UX and constraints. The system should make the right decision easy and the wrong one impossible.

**4. Gates and accountability**
- *Problem:* Members must not submit with unresolved problems or wrong mappings.
- *Decision:* Submit is locked on the server (not just the UI) until Resolve is complete, which requires a validation without wrong mappings. Wrong mappings are fixed on Validate itself and the report is marked outdated until re-validated. Then analysts review each decision (maker-checker).
- *Lesson:* Enforce gates server-side; design for "four eyes" in regulated flows.

**5. Audit without leaking data**
- *Problem:* Regulators and analysts need a full history, but logs must not contain bank data.
- *Decision:* An event table with one row per activity and time; decisions with who and when; payloads with ids and counts only; status timeline computed from the current state plus events.
- *Lesson:* Audit the decisions and metadata; keep content in governed stores.

**6. Concurrency and cost of reading the rules**
- *Problem:* Several onboardings for the same dataset could start at once and all ask the AI to read the same document: slow, costly and inconsistent.
- *Decision:* SQL application lock per dataset; first reader stores the version; others wait and reuse it.
- *Lesson:* Treat expensive LLM results as cached, versioned reference data, and prevent stampedes.

### 11.5 Likely follow-up questions, with answers

**"Why didn't you use an agent for the whole onboarding?"**
Because the process is known and regulated. A fixed workflow is easier to test, explain and audit, and each step can be signed off. The AI makes judgments inside steps; code controls the flow. If I added an agent, it would be inside one step, such as investigating a finding, with read-only tools.

**"How did you know the AI's mappings were good?"**
Server-side checks on every reply (known fields, no duplicates, required fields), member review with clear tabs, analyst review of decisions, and tests on the deterministic parts. The gap I'd close next is a formal eval set of anonymised files with expected mappings, run on every prompt change, with precision on required fields as the headline metric.

**"What did the model get wrong most often, and what did you do?"**
Prepare a real example from your project (for instance, a column holding one field's data but named like another, or ambiguous date formats). Describe how you detected it (validation flagged it as a wrong mapping), how you surfaced it (the finding opens the column's mapping row on Validate), and how you reduced it (prompt rules, sample-based checks).

**"How did you handle prompt changes safely?"**
Prompts lived in one class, so changes were reviewed in pull requests. Reply readers had unit tests with real replies. I'd strengthen this with an eval set run in CI.

**"What happens if the AI platform is down or slow?"**
Calls have a sized timeout, errors become safe user-facing messages, the user's progress is saved, and they can retry or come back later. The progress bar sets expectations during long calls. A next step would be a circuit breaker and clearer status messaging during outages.

**"How did you protect bank data?"**
Access checks per onboarding, no file data in logs (ids and counts only), the platform's PII gate respected with a redacted fallback, secrets outside git, feature flag to switch off. Members never have SBFE change their data; suggested fixes are guidance only.

**"What would you do differently?"**
Formal eval set from day one; token and cost logging per onboarding; structured output if the platform supported it; tracing of each AI call with prompt version; and earlier involvement of analysts in labelling test files.

**"How did you work with the team?"**
Describe your leadership: how you split work (frontend wizard, backend services, rules), set standards (prompts in one place, server-side gates, tests for scoring), reviewed PRs, and worked with analysts and product on the rules and decision options.

**"How would this scale to 10x more banks?"**
Rules are already shared per dataset and read once; reusable mappings make repeat files faster; long AI calls could move to background jobs with notifications; add per-tenant cost tracking and rate limiting toward the AI platform; and dynamic few-shot from approved mappings to raise auto-match rates.

**"Was it really 'AI engineering' if you called someone else's platform?"**
Yes, the core AI engineering problems were all there: unreliable free-text outputs, variance, guardrails that block legitimate requests, cost and latency of model calls, human oversight and auditability. And in my own project, I went one level lower: direct model API calls with structured output, my own retrieval pipeline and an eval suite in CI. (Point to your file 08 project.)

### 11.6 Numbers and facts to prepare

Write these down before interviews, using real values only:

| Fact | Your answer |
|---|---|
| Team size and your role | |
| Timeline (start to first bank live) | |
| Number of banks / datasets onboarded | |
| Typical file size (rows, columns) | |
| Average AI step duration | |
| Auto-match acceptance rate (if measured) | |
| Onboarding time before vs after | |
| Number of findings per file (typical) | |
| Analyst disagreement rate (if measured) | |
| Incidents and how they were resolved | |

If a number is unknown, say so and explain how you would measure it. Never invent numbers; interviewers probe.

### 11.7 Phrases that land well

- "The model proposes, humans decide, and the system constrains both."
- "State lives in the application, not in the prompt."
- "We kept arithmetic and rules in code, and used the model for judgment."
- "We treated the AI's reading of the rules as versioned reference data."
- "We didn't bypass the safety gate; we designed a path that kept its protection."
- "Every AI re-run preserves human decisions."
- "Audit the decisions, not the data."

### 11.8 Phrases to avoid

- "The AI just does it." (Shows no understanding of failure modes.)
- "It's 100% accurate." (No one believes it.)
- "We used AI because it's the future." (No problem-first thinking.)
- Over-claiming ownership of things the AI platform team built. Be precise about what you built.

---

## Key takeaways

- Interviewers look for **evaluation-first thinking**, knowledge of **failure modes**, **simple designs** with justified complexity, **deterministic code** for exact work, and **shipped experience**.
- Use the **9-step design framework**: clarify, success metrics, simplest design, data, model layer, safety, production, evaluation, iteration.
- For RAG designs: hybrid retrieval, reranking, citations, tenant isolation with RLS, and separate retrieval and answer evals.
- For agent designs: workflows first, least-privilege tools, approvals, budgets, traces, durable execution and a kill switch.
- Your **onboarding portal** story covers structured parsing, central prompts, guardrail fallbacks, versioned rules with locking, deterministic scoring, human-in-the-loop with maker-checker review and privacy-safe audit. Tell it with **STAR**, a **2-minute architecture**, and **6 hard decisions**.
- Prepare **real numbers**, admit gaps, and show what you would do next.

---

## Rapid-fire practice

Answer each in one or two sentences, out loud, in under 20 seconds.

**1. Why structured output?** So code can trust the shape of the model's answer; then validate meaning with business rules.

**2. What is recall@k?** The share of questions where a relevant chunk appears in the top k retrieved results.

**3. One sentence on HNSW.** A layered graph of vectors searched greedily from coarse to fine levels for fast approximate nearest neighbours.

**4. Why hybrid search in finance?** Product codes, regulation ids and numbers need exact keyword matching that vectors miss.

**5. What is indirect prompt injection?** Instructions hidden in content the model reads, such as files, documents or web pages.

**6. Best defense against injection?** Limiting what the model can do: least-privilege tools, structured outputs, validation and approvals.

**7. What is MCP?** An open protocol connecting AI hosts to tools, resources and prompts through reusable servers.

**8. Workflow vs agent in one line.** In a workflow code decides the steps; in an agent the model does.

**9. Biggest cost lever at scale?** Routing work to the smallest model that meets the bar, plus prompt caching.

**10. When fine-tune?** For stable form or narrow high-volume tasks where evals show prompting and RAG fall short, never to add changing facts.

**11. What is LLM-as-judge?** Using a model to grade outputs against a rubric, calibrated against human labels.

**12. Why log prompt versions?** To trace any output back to exactly what produced it, for debugging and audit.

