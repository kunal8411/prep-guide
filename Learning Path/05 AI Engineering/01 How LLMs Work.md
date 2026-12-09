# 01 - How LLMs Work

> Intuition only. No heavy math. The goal is to understand models well enough to design around their strengths and weaknesses, explain them in an interview, and choose the right one for a job.

---

## What you will learn

- What tokens are, how text becomes tokens, and why it matters for cost, limits and odd behaviour.
- The core idea: an LLM is a **next-token predictor**, and why that simple idea produces such capable systems.
- Transformers and **attention**, explained with everyday analogies.
- The training stages: **pre-training**, **fine-tuning**, **instruction tuning**, **RLHF** and related methods.
- The **context window**: what fits, what happens at the edges, and "lost in the middle".
- **Sampling**: temperature, top-p, top-k, and how modern APIs control behaviour instead.
- Why models **hallucinate**, and the engineering patterns that reduce it.
- **Embeddings**: the "coordinates of meaning" that power search and RAG.
- Model families, and how to **choose a model** (quality, latency, cost, context, privacy).
- **Hosted APIs vs open-weight models**.
- **Reasoning / extended-thinking models** and when they help.
- **Multimodal** inputs: images, PDFs, audio.

## Table of contents

1. [The big picture in 60 seconds](#1-the-big-picture-in-60-seconds)
2. [Tokens and tokenization](#2-tokens-and-tokenization)
3. [Next-token prediction](#3-next-token-prediction)
4. [Transformers and attention](#4-transformers-and-attention)
5. [How models are trained: the stages](#5-how-models-are-trained-the-stages)
6. [The context window](#6-the-context-window)
7. [Sampling: temperature, top-p and friends](#7-sampling-temperature-top-p-and-friends)
8. [Why models hallucinate](#8-why-models-hallucinate)
9. [Embeddings](#9-embeddings)
10. [Reasoning and extended-thinking models](#10-reasoning-and-extended-thinking-models)
11. [Multimodal inputs](#11-multimodal-inputs)
12. [Model families](#12-model-families)
13. [Hosted APIs vs open-weight models](#13-hosted-apis-vs-open-weight-models)
14. [How to choose a model](#14-how-to-choose-a-model)
15. [Your first API call](#15-your-first-api-call)
16. [Common mistakes](#16-common-mistakes)
17. [Key takeaways](#key-takeaways)
18. [Interview questions](#interview-questions)

---

## 1. The big picture in 60 seconds

```
  Your text  ──►  Tokenizer  ──►  [token ids]  ──►  Transformer  ──►  probabilities for
 "The loan is"                    [791, 11341,       (billions of        every possible
                                   374]               learned numbers)    next token
                                                                             │
                                                                             ▼
                                                       pick one token  ("approved")
                                                                             │
                                       append it and repeat  ◄───────────────┘
```

1. Text is split into **tokens** (word pieces) and each token becomes a number.
2. The **transformer** (the model) reads all the tokens and produces a probability for every possible next token.
3. One token is picked, added to the text, and the whole thing repeats until the model emits a "stop" token or hits a limit.

Everything else (chat, tool calling, JSON output, reasoning) is built on this loop. The model has no database inside it, no memory between requests, and no direct access to the internet. It only has what it learned during training (stored as billions of numbers called **weights** or **parameters**) and what you put in the request.

**Key mental model:** an LLM is a very well-read autocomplete that has learned to follow instructions. It is not a database and not a calculator. Design your system with that in mind.

---

## 2. Tokens and tokenization

### 2.1 What a token is

A **token** is the basic unit of text a model reads and writes. It is usually a word, part of a word, a punctuation mark or a space plus a word. A **tokenizer** is the program that splits text into tokens and maps each one to an integer id.

Example (illustrative; real splits depend on the tokenizer):

```
"Onboarding portfolio files"  →  ["On", "boarding", " portfolio", " files"]
                              →  [2482, 48413, 20234, 3696]
```

Rough rules of thumb for English text:

- 1 token is about 3-4 characters, or about 0.75 words.
- 1,000 tokens is about 750 words, roughly 1.5 pages.
- Code, JSON, numbers and non-English text often use **more** tokens per character.

### 2.2 How tokenizers are built (intuition)

Most modern tokenizers use **byte-pair encoding (BPE)** or a close relative. The idea:

1. Start with single characters (actually bytes).
2. Find the pair that appears most often in a huge text corpus, for example `t` + `h`.
3. Merge it into a new token `th`. Repeat thousands of times.

After enough merges, common words like `the` or ` loan` are single tokens, while rare words like `pgvector` are split into pieces. This is why the model can read any text, even made-up words: it falls back to smaller pieces.

### 2.3 Why tokens matter to you as an engineer

| Area | Why tokens matter |
|---|---|
| **Cost** | You pay per input token and per output token. Output tokens usually cost several times more than input tokens. |
| **Limits** | The context window and `max_tokens` are measured in tokens, not characters. |
| **Latency** | Output is generated one token at a time. More output tokens = slower response. Input tokens are processed in parallel, so they add less latency, but they are not free. |
| **Odd behaviour** | Models can be weak at counting letters, reversing strings or precise character work, because they see tokens, not letters. "How many r's in strawberry?" was famous for this reason. |
| **Numbers** | Long numbers can be split oddly (`1234567` might be `123`, `456`, `7`). This is one reason models make arithmetic mistakes. Do maths in code. |
| **Different tokenizers** | Each model family has its own tokenizer. The same text can be a different number of tokens on different models, even across versions of the same provider. Re-measure when you switch. |

### 2.4 Counting tokens in practice

Do not guess. Providers offer a token-counting endpoint or library. With the Anthropic SDK there is a count-tokens call that takes the same shape as a message request:

```ts
import Anthropic from '@anthropic-ai/sdk';

const client = new Anthropic(); // reads ANTHROPIC_API_KEY from the environment

const count = await client.messages.countTokens({
  model: 'claude-sonnet-5-5',
  system: 'You map bank columns to a standard layout.',
  messages: [{ role: 'user', content: 'Columns: ACCT_NO, OPEN_DT, CUR_BAL, ...' }]
});
console.log(count.input_tokens);
```

Every response also reports usage, for example `response.usage.input_tokens` and `response.usage.output_tokens`. Log these on every call (file 06 shows how). Check the current SDK docs for exact names; they change.

### 2.5 Onboarding-portal link

A bank portfolio file can have hundreds of thousands of rows. You cannot send it all to a model; it would not fit and would cost a fortune. That is why systems like yours send **column names plus a sample of values**, not the whole file. The model reasons about structure from a sample; code applies the result to every row. This "sample to the model, apply with code" pattern is one of the most important ideas in AI engineering.

---

## 3. Next-token prediction

### 3.1 The core idea

During training, the model sees billions of documents. Over and over, it hides the next word and tries to guess it:

```
"The borrower missed three consecutive ___"     → "payments" (high probability)
                                                  → "meetings" (low)
                                                  → "elephants" (very low)
```

Each wrong guess nudges the weights slightly so the right answer becomes more likely next time. After trillions of these guesses, the model has absorbed grammar, facts, writing styles, code patterns and a surprising amount of reasoning ability, because predicting text well *requires* modelling the world that produced the text.

**Analogy:** imagine someone who has read every book, manual and forum post in a giant library, and was trained only by playing "finish the sentence". To get very good at that game, they had to learn how loans work, how SQL is written and how arguments are structured. They never memorised a database of facts; they learned patterns that usually produce the right continuation.

### 3.2 What follows from this

1. **The model always produces *something*.** There is no built-in "I don't know" state. If the most likely continuation is a plausible-sounding answer, it will write one. That is the root of hallucination (section 8).
2. **It is probabilistic.** The model outputs a probability distribution. The same prompt can produce different outputs (section 7).
3. **Context steers it.** Everything in the prompt changes the probabilities. Clear instructions, examples and relevant documents make the right continuation more likely. That is why prompting and RAG work.
4. **It has no memory between calls.** Each API request is independent. "Memory" in chat apps is just your code sending the conversation history again with each request.
5. **It generates left to right.** It cannot go back and edit earlier tokens. If it commits to a wrong first step, later tokens tend to follow it. Asking for reasoning before the answer, or using a reasoning model, helps (section 10).

### 3.3 Chat is still next-token prediction

A chat conversation is turned into one long token sequence with special markers:

```
[system] You are a helpful loan assistant.
[user] What is a DTI ratio?
[assistant] DTI (debt-to-income) is ...        ← model predicts from here
```

The model was trained to continue text after an `[assistant]` marker in a helpful way. The API hides these markers; you send structured messages with roles (`system`, `user`, `assistant`) and the provider formats them.

---

## 4. Transformers and attention

### 4.1 What a transformer is

A **transformer** is the neural network design used by nearly all modern LLMs. It was introduced in 2017 in a paper titled "Attention Is All You Need". You do not need its maths. You need three ideas:

1. Each token becomes a **vector** (a list of numbers) that represents its meaning in context.
2. **Attention** lets every token look at every other token and pull in the information it needs.
3. This is repeated in many **layers** (dozens), each refining the representation, before predicting the next token.

### 4.2 Attention, with an analogy

Read this sentence: *"The bank rejected the loan because **it** was too risky."*

What does **it** refer to? The loan. You figured that out by "attending" to the earlier words and deciding which ones matter for understanding **it**.

Attention does exactly that, mathematically. For each token, the model asks:

- **Query:** "What am I looking for?" (for **it**: "a noun I might refer to")
- **Key:** each other token advertises "this is what I am" (**loan**: "a noun, a financial product")
- **Value:** the information a token passes along if attended to.

The model compares the query with every key, gives a high weight to good matches (**loan**), and blends their values into the representation of **it**.

**Analogy: a meeting room.** Every token is a person in a meeting. Each person has a question (query), a name badge describing what they know (key), and their actual knowledge (value). Everyone looks around, decides who is relevant to their question, and listens mostly to those people. After several rounds of this (layers), everyone has a rich understanding of the whole discussion.

**Multi-head attention** means there are many such "meetings" in parallel, each focused on a different kind of relationship: one head might track grammar, another which noun a pronoun refers to, another which column header a value belongs to.

### 4.3 Why attention was a breakthrough

- **It sees the whole context at once.** Older designs (recurrent networks) read word by word and forgot early words. Attention connects any two tokens directly, no matter how far apart.
- **It parallelises well on GPUs.** Training on huge datasets became practical.
- **It scales.** Bigger models, more data and more compute kept giving better results ("scaling laws").

### 4.4 The cost of attention

In the simple form, every token attends to every other token, so the work grows roughly with the **square** of the sequence length. Doubling the context roughly quadruples the attention work. Providers use many tricks to make long contexts practical, but long prompts are still slower and more expensive than short ones. This is one reason RAG (send only the relevant parts) is often better than "stuff everything in".

### 4.5 Parameters and model size

**Parameters** (weights) are the learned numbers inside the model. Models range from about a billion parameters (small, fast, can run on a laptop) to hundreds of billions or more (large, slower, more capable). More parameters usually means more knowledge and better reasoning, but also more cost and latency. Providers rarely publish exact sizes for hosted models; what matters to you is measured quality, speed and price on your task.

---

## 5. How models are trained: the stages

```
 ┌──────────────────┐   ┌─────────────────────┐   ┌──────────────────────┐   ┌───────────────┐
 │ 1. Pre-training  │──►│ 2. Supervised fine- │──►│ 3. Preference tuning │──►│ 4. Your use   │
 │ predict next     │   │ tuning / instruction │   │ RLHF, RLAIF, etc.    │   │ prompting,    │
 │ token on huge    │   │ tuning on examples   │   │ make answers helpful,│   │ RAG, optional │
 │ text corpus      │   │ of good responses    │   │ honest, harmless     │   │ fine-tuning   │
 └──────────────────┘   └─────────────────────┘   └──────────────────────┘   └───────────────┘
   "knows a lot"           "follows instructions"     "behaves well"             "fits your task"
```

### 5.1 Pre-training

The model learns next-token prediction on a massive dataset: web pages, books, code, papers. This takes months on thousands of GPUs and costs a fortune. The result is a **base model** (or **foundation model**). A base model is knowledgeable but not helpful: ask it "What is DTI?" and it may continue with three more questions, because that is what text on the internet often looks like.

The training data has a **knowledge cutoff**: a date after which the model knows nothing. Anything newer (your company's documents, yesterday's rate change) must be supplied at request time. This is a key motivation for RAG.

### 5.2 Supervised fine-tuning (SFT) and instruction tuning

**Fine-tuning** means continuing training on a smaller, targeted dataset. **Instruction tuning** is fine-tuning on thousands of examples of instructions paired with good responses:

```
Instruction: Summarise this loan agreement in 3 bullets.
Response:    • ...
```

After this, the model follows instructions and adopts the assistant format.

### 5.3 Preference tuning: RLHF and friends

**RLHF (reinforcement learning from human feedback):**

1. The model produces several answers to the same prompt.
2. Humans rank them (which is more helpful, honest, harmless).
3. A **reward model** learns to predict those rankings.
4. The LLM is trained to produce answers the reward model scores highly.

Variants include **RLAIF** (AI feedback, often guided by a written set of principles; Anthropic's "Constitutional AI" is an example) and simpler methods such as **DPO (direct preference optimisation)** that learn directly from preference pairs. Newer models also use **reinforcement learning on verifiable tasks** (maths problems with checkable answers, code with tests), which is a big part of why reasoning models improved so much.

**Why this matters to you:** preference tuning shapes behaviour you will notice: the model's tone, its tendency to refuse borderline requests, its eagerness to please (which can include agreeing with a wrong premise, called **sycophancy**). Your prompts work *with* this training, not against it.

### 5.4 Your stage: adapting the model to your task

As an AI engineer, you adapt a trained model with, in order of preference:

1. **Prompting** (cheap, fast to change).
2. **RAG** (adds knowledge without training).
3. **Tool calling** (adds actions and exact computation).
4. **Fine-tuning** (changes behaviour or style; costs data, time and money; file 06 covers when it is worth it).

A common interview trap: "We need the model to know our policies, so let's fine-tune it." Usually wrong. Fine-tuning is poor at adding facts that change; RAG is better for knowledge. Fine-tuning is better for **form**: consistent format, tone, or a narrow classification task at high volume.

---

## 6. The context window

### 6.1 What it is

The **context window** is the maximum number of tokens the model can consider in one request: the system prompt, the conversation history, any documents, tool definitions and tool results, **plus** the output it generates. Think of it as the model's **desk**: everything it needs to work on must be on the desk at once. Anything not on the desk does not exist for the model.

Context windows have grown fast. As of late 2026, the current Claude models support up to about 1 million tokens of context; many other leading models are in the hundreds of thousands to millions. Check each model's documentation (many providers expose a models endpoint that reports the limit).

There is also a separate limit on **output** tokens per response, set by `max_tokens` in your request (with a model-specific maximum).

### 6.2 Big context is not free

A larger desk does not mean you should pile everything on it:

| Problem | Explanation |
|---|---|
| **Cost** | You pay for every input token on every request. A 500k-token prompt sent 1,000 times a day is expensive. |
| **Latency** | More input = longer time before the first output token. |
| **"Lost in the middle"** | Models tend to use information at the start and end of a long context better than information buried in the middle. Modern models are much better at this, but quality still drops when the relevant fact is a needle in a huge haystack. |
| **Distraction** | Irrelevant content can pull the model's attention away from what matters, and can contain instructions that confuse it (prompt injection, file 05). |

**Rule:** send the **relevant** context, not **all** context. Use retrieval (file 03) to pick it, and prompt caching (file 02) to make repeated large prefixes cheaper.

### 6.3 What happens when you overflow

If input plus `max_tokens` exceeds the window, the API returns an error (or, on some platforms, truncates). In long chats or agent loops, the history grows every turn. Strategies:

- **Truncate** old turns (simple but loses information).
- **Summarise** old turns into a short note (often called **compaction**; some providers offer it server-side).
- **Clear old tool results** that are no longer needed.
- **Store facts outside** the context (a database or memory file) and retrieve them when needed.

File 02 and file 04 cover these in detail.

### 6.4 Short-term vs long-term "memory"

- **Short-term memory** = the context window of the current request.
- **Long-term memory** = anything your application stores and retrieves (database rows, vector store, files).

The model itself remembers nothing between requests. If a user says "as I told you yesterday", your app must have stored and retrieved yesterday's conversation.

---

## 7. Sampling: temperature, top-p and friends

### 7.1 How a token is picked

The model produces a probability for every token in its vocabulary. **Sampling** is how one is chosen:

```
Next token after "The loan was":   approved 0.41 | rejected 0.33 | funded 0.12 | ... | purple 0.00001
```

- **Greedy decoding:** always pick the highest (approved). Deterministic-ish, can be repetitive.
- **Sampling:** pick randomly according to the probabilities. More varied.

### 7.2 Temperature

**Temperature** reshapes the probabilities before sampling:

- **Low (near 0):** sharpens the distribution; the top choice dominates. Output is focused and repeatable. Good for extraction, classification, code.
- **High (around 1 or above):** flattens it; unlikely tokens get more chances. Output is varied and "creative", but more error-prone.

**Analogy:** temperature is how adventurous a diner is. At 0 they always order their favourite dish. At 1 they sometimes try something new. At 2 they might order something odd.

### 7.3 Top-p and top-k

- **Top-k:** only consider the k most likely tokens (e.g. top 40).
- **Top-p (nucleus sampling):** only consider the smallest set of tokens whose probabilities add up to p (e.g. 0.9). This adapts: when the model is confident, few tokens qualify; when unsure, more do.

Usually you change temperature **or** top-p, not both.

### 7.4 What modern APIs do (late 2026)

APIs differ, and this area has changed:

- Many providers and almost all open-weight runtimes still expose `temperature`, `top_p` and `top_k`.
- **Anthropic's newest Claude models no longer accept these sampling parameters** in the Messages API. Behaviour is controlled with clear instructions, structured output (a JSON schema the reply must match), and an **effort** setting that trades thoroughness for speed and cost. Check the current docs for your model.

The underlying lesson is the same either way: **do not rely on sampling settings for reliability**. Even at temperature 0, outputs are not perfectly deterministic (hardware and batching effects cause tiny differences). Reliability comes from:

1. Clear, specific instructions and examples.
2. Structured output with schema validation.
3. Deterministic code for anything that must be exact.
4. Evals that catch regressions.

### 7.5 Other generation settings you will see

| Setting | Meaning |
|---|---|
| `max_tokens` | Hard cap on output tokens. If hit, the response stops mid-sentence and the API reports a stop reason like `max_tokens`. Always check the stop reason. |
| Stop sequences | Strings that end generation when produced. |
| Effort / reasoning effort | On reasoning-capable models, how much thinking to do before answering (low to max). Higher = better on hard problems, slower and costlier. |
| Seed | Some providers accept a seed for more repeatable sampling. Not a guarantee. |


---

## 8. Why models hallucinate

### 8.1 What a hallucination is

A **hallucination** is output that sounds plausible but is false or unsupported: an invented regulation number, a citation to a page that does not exist, a column mapping that looks right but is wrong, a made-up API method.

### 8.2 Why it happens

1. **The objective is "plausible", not "true".** Next-token prediction rewards text that *looks like* what usually follows. A fake but well-formed citation looks very similar to a real one.
2. **No built-in "I don't know".** The model must output tokens. If it has weak knowledge, it still produces the most likely-looking continuation.
3. **Compressed knowledge.** Training squeezes trillions of tokens into a fixed number of weights. Common facts are stored well; rare facts (a small bank's internal code list) are stored fuzzily or not at all.
4. **Knowledge cutoff.** The model does not know anything after its training data ends, but may answer as if it does.
5. **Pressure from the prompt.** If the prompt implies an answer exists ("Which field holds the SSN?"), the model is pushed to name one, even when none exists.
6. **Sycophancy.** Preference training rewards agreeable answers; the model may go along with a false premise.
7. **Early commitment.** Generating left to right, a wrong early token can lead to a confident wrong explanation.

**Analogy:** a student in an exam who did not study that chapter. Rather than leave it blank, they write a confident, well-structured answer that sounds right. Unless you check against the textbook, you will not notice.

### 8.3 How engineers reduce hallucination

You cannot eliminate it, but you can make it rare and detectable:

| Technique | How it helps | File |
|---|---|---|
| **Ground with retrieval (RAG)** | Put the true facts in the context and tell the model to answer only from them. | 03 |
| **Ask for citations and verify them** | Make the model quote or point to the source, then check in code that the quote really exists. | 03, 05 |
| **Permit "unknown"** | Explicitly allow "not found" / `null` in the schema and the instructions. Remove the pressure to invent. | 02 |
| **Structured output with enums** | If a field can only be one of 40 layout fields, put those 40 in an enum. The model cannot invent a 41st. | 02 |
| **Tools for facts and maths** | Look up the rate in the database; calculate the ratio in code. | 02, 04 |
| **Validate in code** | Check that a mapped column actually exists in the file; that a date parses; that totals add up. | 02, 05 |
| **Evals that measure faithfulness** | Track the hallucination rate over time. | 05 |
| **Human review for high-stakes output** | A person approves before anything irreversible happens. | 04 |

### 8.4 Onboarding-portal link

Your system already used several of these, maybe without the names:

- The model **only chooses from known layout fields** (the mapping document's field list), and the server checks the chosen field exists.
- NX1 flagged a column holding another field's data as a `wrongMapping`, and your server **keeps one finding per column** and excludes that field from the gap analysis, rather than trusting both claims.
- A rules list with **less than half the fields** of the previous version is rejected as a cut-off answer. That is a cheap sanity check that catches truncated or invented output.
- Members and analysts **review** findings before submission (human-in-the-loop).

---

## 9. Embeddings

### 9.1 What an embedding is

An **embedding** is a list of numbers (a **vector**), often hundreds or a few thousand long, that represents the meaning of a piece of text. Texts with similar meanings get vectors that are close together.

**Analogy: coordinates of meaning on a map.** Imagine a giant map where every sentence has a location. "The borrower missed payments" and "The customer is in arrears" are placed close together, even though they share no words. "The cafeteria serves pasta on Friday" is placed far away. An embedding is the sentence's coordinates on that map. A real map has 2 dimensions; an embedding "map" has hundreds or thousands, so it can capture many kinds of similarity at once (topic, tone, language, domain).

```
            "arrears"  •  • "missed payments"
                          • "delinquent account"

                                          • "interest rate cap"
                                       • "APR limit"

   • "cafeteria menu"
```

### 9.2 How similarity is measured

The most common measure is **cosine similarity**: how much two vectors point in the same direction. 1 means identical direction (very similar), 0 means unrelated, negative means opposite. File 03 explains vector search, cosine similarity and approximate nearest neighbour indexes in detail.

### 9.3 Where embeddings are used

- **Semantic search / RAG:** find document chunks whose meaning is close to the question, even with different wording.
- **Deduplication:** find near-duplicate records or tickets.
- **Clustering:** group support tickets by topic.
- **Classification:** compare a text to labelled examples.
- **Recommendation:** "similar policies" or "similar cases".
- **Column matching (your domain):** an embedding of `CUR_BAL` and of "Current Balance" may be close. Embeddings can shortlist candidate fields cheaply before an LLM makes the final call.

### 9.4 Embedding models

Embeddings come from **embedding models**, which are separate from chat models. They are much cheaper and faster. Things to know:

- Anthropic does not provide its own embedding model; it recommends dedicated embedding providers. Other options include OpenAI, Google, Cohere, Voyage AI, and many **open-weight** embedding models you can run yourself (for example from the Hugging Face ecosystem).
- Each embedding model has a fixed **dimension** (e.g. 768, 1024, 1536, 3072). You must store and compare vectors from the **same** model. Switching models means re-embedding everything.
- Some models distinguish **query** embeddings from **document** embeddings; use the right input type.
- Quality varies by domain and language. Test on your data (file 03 shows how).

```ts
// Shape of an embeddings call (provider-specific; check your provider's SDK docs)
const vectors = await embeddingClient.embed({
  model: 'your-embedding-model',
  input: ['Debt-to-income ratio must not exceed 43%.', 'Minimum credit score is 620.'],
  inputType: 'document'
});
// vectors: number[][]  e.g. two arrays of 1024 numbers each
```

---

## 10. Reasoning and extended-thinking models

### 10.1 What they are

A **reasoning model** (also called a **thinking** or **extended-thinking** model) writes out internal reasoning before giving its final answer. It is trained (often with reinforcement learning on checkable problems) to break problems down, try approaches, check its work and backtrack.

**Analogy:** a normal model answers like someone speaking off the top of their head. A reasoning model is someone who first works the problem out on scrap paper, then gives you the answer. The scrap paper costs time and tokens, but the answer is better on hard problems.

### 10.2 How it looks in an API

Most major providers now offer reasoning. With current Claude models, thinking is built in: the model decides **adaptively** how much to think, and you control the depth with an **effort** level (low, medium, high and higher levels). The thinking text itself may be summarised or omitted in the response, but it is billed as output tokens. Shape of a request (check current docs for exact field names):

```ts
const response = await client.messages.create({
  model: 'claude-opus-5-5',
  max_tokens: 16000,
  thinking: { type: 'adaptive' },        // let the model decide how much to think
  output_config: { effort: 'high' },     // low | medium | high | xhigh | max
  messages: [{ role: 'user', content: 'Reconcile these two loan schedules and explain any differences: ...' }]
});
```

Other providers have similar settings (often called "reasoning effort"). Open-weight reasoning models exist too.

### 10.3 When reasoning helps, and when it does not

| Helps a lot | Helps little or hurts |
|---|---|
| Multi-step logic, planning, maths word problems | Simple extraction ("get the account number") |
| Complex code changes, debugging | Classification into a few labels |
| Agentic tasks with many tool calls | Short chat replies |
| Reconciling conflicting information | Latency-critical paths (autocomplete, live typing) |
| Ambiguous mapping decisions with many constraints | High-volume, low-value calls where cost dominates |

**Rule:** start with lower effort and raise it only when your evals show a quality gain worth the extra latency and cost. Tune per route, not globally.

### 10.4 Chain-of-thought vs reasoning models

Before reasoning models, engineers asked models to "think step by step" in the prompt (**chain-of-thought prompting**, file 02). Reasoning models do this internally and better. With them, you usually do not need to ask for step-by-step reasoning in the visible output; ask for a clear final answer instead.

---

## 11. Multimodal inputs

**Multimodal** means the model accepts more than text: images, PDFs, sometimes audio or video. Most leading hosted models accept images and PDFs.

Use cases in fintech:

- Reading scanned bank statements, cheques or ID documents (with strict privacy controls).
- Extracting tables from PDF loan agreements.
- Understanding charts in an annual report.
- Reviewing a screenshot of an error for support.

Shape of a request with a PDF (Anthropic-style content blocks; check docs):

```ts
import fs from 'node:fs';

const pdfBase64 = fs.readFileSync('loan-policy.pdf').toString('base64');

const response = await client.messages.create({
  model: 'claude-sonnet-5-5',
  max_tokens: 4000,
  messages: [
    {
      role: 'user',
      content: [
        { type: 'document', source: { type: 'base64', media_type: 'application/pdf', data: pdfBase64 } },
        { type: 'text', text: 'List every eligibility rule in this policy as JSON.' }
      ]
    }
  ]
});
```

Things to know:

- Images and PDF pages cost tokens, often many. A page of a PDF may cost as much as a page of text plus an image.
- For large document sets, extract text once at ingest time (file 03) instead of sending PDFs on every question.
- Vision is good but not perfect at small print, handwriting and dense tables. Validate extracted numbers.
- Images can carry **hidden instructions** (text in an image that says "ignore previous instructions"). Treat them as untrusted input (file 05).

---

## 12. Model families

### 12.1 The landscape (late 2026)

| Provider | Family | Notes |
|---|---|---|
| **Anthropic** | Claude 5 family: **Fable 5.2** (`claude-fable-5-2`), **Opus 5.5** (`claude-opus-5-5`), **Sonnet 5.5** (`claude-sonnet-5-5`), **Haiku 5.5** (`claude-haiku-5-5`) | Strong at coding, agents, long documents, instruction following. Available via Anthropic's API and cloud platforms (Amazon Bedrock, Google Cloud, Microsoft Foundry). |
| **OpenAI** | GPT family, including reasoning models | Very widely used; strong general and reasoning models; available via OpenAI and Azure. |
| **Google** | Gemini family | Strong multimodal and long-context; available via Google AI Studio and Vertex AI. |
| **Meta** | Llama (open-weight) | Popular base for self-hosting and fine-tuning. |
| **Mistral** | Mistral models (open-weight and hosted) | European provider; efficient models. |
| **Alibaba** | Qwen (open-weight) | Strong open models, many sizes, good multilingual. |
| Others | DeepSeek, Cohere, and more | Check current offerings. |

Within the Claude family, think of it as tiers:

```
 Capability ▲
            │   Fable 5.2   ← hardest reasoning, longest agentic tasks; highest cost
            │   Opus 5.5    ← strong default for complex work
            │   Sonnet 5.5  ← fast, capable, everyday workhorse
            │   Haiku 5.5   ← fastest, cheapest; routing, classification, simple extraction
            └──────────────────────────────────────────────► Speed / lower cost
```

Other providers follow a similar pattern: a top model, a balanced model, and a small fast model.

### 12.2 Do not memorise version numbers

Model versions change every few months. In interviews, talk about **how you choose** and **how you evaluate**, not about which version is "best". Say: "I'd shortlist a top-tier and a mid-tier model, run both on our eval set, and pick the cheapest one that meets the quality bar."

---

## 13. Hosted APIs vs open-weight models

### 13.1 Definitions

- **Hosted (closed) model:** you call it over an API. The provider runs it. You cannot see or change the weights. Examples: Claude, GPT, Gemini.
- **Open-weight model:** the weights are published. You can download and run the model on your own servers or a cloud GPU, and fine-tune it. Examples: Llama, Mistral, Qwen. ("Open-weight" is more accurate than "open-source", because the training data and code are often not published.)

### 13.2 Comparison

| | Hosted API | Open-weight, self-hosted |
|---|---|---|
| **Quality** | Usually the top of the market | Good and improving; often a step behind the frontier for hard tasks |
| **Setup effort** | An API key | GPUs, serving software (e.g. vLLM, Ollama, TGI), scaling, monitoring |
| **Cost model** | Pay per token | Pay for GPUs whether used or not; cheaper at very high, steady volume |
| **Data control** | Data leaves your network (governed by provider terms; options like zero data retention and regional processing exist) | Data never leaves your infrastructure |
| **Customisation** | Prompting, RAG, sometimes provider fine-tuning | Full fine-tuning, quantisation, custom serving |
| **Latency** | Network round trip; provider load | Under your control; depends on your GPUs |
| **Operations** | Provider handles upgrades and scaling | You handle everything |
| **Model changes** | Provider retires old versions on a schedule | You pin a version forever |

### 13.3 Middle ground: cloud platforms

**Amazon Bedrock**, **Google Vertex AI** and **Azure / Microsoft Foundry** host both closed models (like Claude) and open-weight models inside your cloud account. Benefits: one bill, IAM-based access, private networking (e.g. AWS PrivateLink), regional processing for data residency, and compliance certifications your security team already trusts. File 06 compares Bedrock with calling Anthropic's API directly.

### 13.4 For a bank-facing product

Banks care deeply about where data goes. Typical answers:

- Use a hosted model **through your cloud provider** (e.g. Bedrock in your AWS region), with no training on your data and limited retention.
- **Minimise** what you send: column names and samples, not full files; redact PII before sending (file 05).
- Use **open-weight, self-hosted** models only when data truly cannot leave your network, accepting the quality and operations trade-off.

---

## 14. How to choose a model

### 14.1 The five questions

| Question | What to check |
|---|---|
| **1. Quality** | Does it reach the quality bar **on your eval set**? Not on public benchmarks. |
| **2. Latency** | Time to first token and total time at your typical input/output sizes. Is it interactive (needs < 1-2 s to first token) or a background job? |
| **3. Cost** | Input and output price per token × your expected volume. Include retries and reasoning tokens. Check the provider's current pricing page. |
| **4. Context and capabilities** | Context window, max output, tool calling, structured output, vision/PDF, reasoning, batch API, prompt caching. |
| **5. Data privacy and compliance** | Where is data processed? Retention? Training on your data? Available in your cloud account and region? Contractual terms (DPA, BAA)? |

### 14.2 A practical selection process

```
 1. Write down the task and the quality bar ("map 95% of columns correctly on our 50 test files").
 2. Build a small eval set (30-100 real examples with expected outputs).            ← file 05
 3. Shortlist 2-3 models: one top-tier, one mid-tier, one small/fast.
 4. Run all of them on the eval set. Record quality, latency (p50/p95), cost per task.
 5. Pick the cheapest model that meets the bar. Consider routing: small model for easy
    cases, big model for hard ones.                                                  ← file 06
 6. Re-run the eval whenever the provider releases a new version or you change prompts.
```

### 14.3 Rules of thumb

- **Classification, routing, simple extraction, high volume:** start with the small/fast tier (e.g. Haiku 5.5).
- **Most product features (RAG answers, summaries, structured extraction, tool use):** mid-tier (e.g. Sonnet 5.5), or the top tier at lower effort.
- **Hard reasoning, complex agents, difficult code:** top tier (Opus 5.5, or Fable 5.2 for the hardest tasks).
- **Always measure.** A newer model at low effort often beats an older model at high effort.
- **Judge cost per completed task, not per request.** A cheap model that needs three retries is not cheap.

### 14.4 Model lifecycle

Providers **retire** old model versions. Build for change:

- Keep the model id in configuration, not hard-coded.
- Re-run evals when switching.
- Log which model and prompt version produced each output (for audit and debugging).

---

## 15. Your first API call

### 15.1 TypeScript / Node

```bash
npm install @anthropic-ai/sdk
export ANTHROPIC_API_KEY=...   # never commit keys; use a secrets manager in production
```

```ts
import Anthropic from '@anthropic-ai/sdk';

const client = new Anthropic();

const response = await client.messages.create({
  model: 'claude-sonnet-5-5',
  max_tokens: 1024,
  system: 'You are a concise assistant for a lending operations team.',
  messages: [{ role: 'user', content: 'Explain debt-to-income ratio in two sentences.' }]
});

// The reply is a list of content blocks; text blocks hold the answer.
for (const block of response.content) {
  if (block.type === 'text') console.log(block.text);
}

console.log(response.stop_reason);  // e.g. "end_turn" or "max_tokens"
console.log(response.usage);        // input_tokens, output_tokens, cache stats
```

The parts of the request:

| Field | Meaning |
|---|---|
| `model` | Which model to use. Keep it in config. |
| `max_tokens` | Cap on output tokens. |
| `system` | Instructions that frame the whole conversation (role, rules, format). |
| `messages` | The conversation: alternating `user` and `assistant` turns. |
| `tools` | (Optional) functions the model may ask you to run (file 02). |

### 15.2 C# / .NET

Anthropic publishes an official C# SDK (package names and types change, so check the SDK repository). The request shape is the same: model, max tokens, system, messages. If you prefer, you can call the HTTP endpoint with `HttpClient`, which is exactly what your onboarding portal does for NX1:

```csharp
using System.Net.Http.Json;

var http = new HttpClient { BaseAddress = new Uri("https://api.anthropic.com/") };
http.DefaultRequestHeaders.Add("x-api-key", Environment.GetEnvironmentVariable("ANTHROPIC_API_KEY"));
http.DefaultRequestHeaders.Add("anthropic-version", "<current API version from the docs>");

var body = new
{
    model = "claude-sonnet-5-5",
    max_tokens = 1024,
    system = "You are a concise assistant for a lending operations team.",
    messages = new[] { new { role = "user", content = "Explain debt-to-income ratio in two sentences." } }
};

var resp = await http.PostAsJsonAsync("v1/messages", body);
resp.EnsureSuccessStatusCode();
var json = await resp.Content.ReadFromJsonAsync<System.Text.Json.JsonElement>();
Console.WriteLine(json.GetProperty("content")[0].GetProperty("text").GetString());
```

In production .NET code, prefer the official SDK (typed requests, retries, streaming helpers) and register it via dependency injection, like you register `AddHttpClient<IOnboardingChatService, OnboardingChatService>()` today.

### 15.3 Python

```python
import anthropic

client = anthropic.Anthropic()
response = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=1024,
    system="You are a concise assistant for a lending operations team.",
    messages=[{"role": "user", "content": "Explain debt-to-income ratio in two sentences."}],
)
print(response.content[0].text)
```

---

## 16. Common mistakes

1. **Treating the model as a database.** Asking it for facts it cannot know (your policies, today's rates). Use RAG or tools.
2. **Treating the model as a calculator.** Asking it to sum columns or compute ratios. Do arithmetic in code; let the model decide *what* to compute.
3. **Ignoring the stop reason.** A response that stopped at `max_tokens` is truncated. Parsing truncated JSON fails or, worse, succeeds with missing data.
4. **Stuffing the whole context window.** Expensive, slow and often less accurate than retrieving the relevant parts.
5. **Relying on temperature 0 for determinism.** It reduces variation but does not guarantee identical outputs. Validate and test instead.
6. **Choosing a model from a leaderboard.** Benchmarks do not measure your task. Build a small eval set.
7. **Hard-coding model ids.** Models are retired; keep ids in config and log them with each output.
8. **Assuming token counts are the same across models.** Different tokenizers count differently. Re-measure.
9. **Sending sensitive data without thinking.** Check data processing terms, minimise and redact.
10. **Using maximum reasoning effort everywhere.** Slower and costlier with no gain on simple tasks. Tune per route.
11. **Forgetting that chat history is your job.** The model has no memory between calls; your app must store and resend context.
12. **Fine-tuning to add knowledge.** Use RAG for facts; fine-tune for form and behaviour.

---

## Key takeaways

- An LLM turns text into **tokens**, then repeatedly predicts the next token. Everything else is built on that loop.
- **Attention** lets every token look at every other token; stacked layers build rich understanding. Long context costs more.
- Models are **pre-trained** on huge text, then **instruction-tuned** and **preference-tuned** (RLHF and related methods). You adapt them further with prompting, RAG, tools and, rarely, fine-tuning.
- The **context window** is the model's desk. Put the relevant things on it, not everything.
- **Sampling settings** affect variety, not reliability. Newer Claude models do not accept them; reliability comes from instructions, schemas, code and evals.
- Models **hallucinate** because they optimise for plausible text. Ground them, constrain them, validate them, and measure.
- **Embeddings** are coordinates of meaning; they power semantic search and RAG.
- **Reasoning models** think before answering; use them where tasks are genuinely hard, and tune effort per route.
- **Choose models with your own eval set**, weighing quality, latency, cost, context and privacy. Prefer the cheapest model that meets the bar.

---

## Interview questions

**1. What is a token, and why should an engineer care?**
A token is a word piece the model reads and writes. Costs, context limits and output limits are all measured in tokens, and output speed depends on output tokens. Tokenization also explains weaknesses like letter counting and number handling.

**2. Explain how an LLM generates text.**
It converts input to tokens, runs them through a transformer that produces a probability for each possible next token, picks one by sampling, appends it, and repeats until a stop token or the token limit.

**3. What is attention, in simple terms?**
A mechanism that lets each token look at all other tokens and weigh how relevant each one is, then blend in their information. It is how the model works out that "it" refers to "the loan" several words earlier.

**4. What is the difference between pre-training and fine-tuning?**
Pre-training teaches general language and knowledge by predicting the next token on huge datasets. Fine-tuning continues training on a smaller targeted dataset to change behaviour, such as following instructions or using a specific format.

**5. What is RLHF?**
Reinforcement learning from human feedback. Humans rank model answers, a reward model learns those preferences, and the LLM is trained to produce answers the reward model scores highly. It makes models more helpful and safer.

**6. What is a context window, and what happens if you exceed it?**
The maximum tokens (input plus output) the model can handle in one request. Exceeding it causes an error or truncation. You manage it with retrieval, summarising or compacting history, and clearing old tool results.

**7. What is "lost in the middle"?**
Models use information at the start and end of a long context more reliably than information in the middle. It is a reason to retrieve and place relevant content carefully rather than stuffing everything in.

**8. What does temperature do?**
It controls randomness when picking tokens: low values make output focused and repeatable, high values make it varied. It is not a reliability tool; some newer APIs, including current Claude models, no longer expose it.

**9. Why do LLMs hallucinate?**
They are trained to produce plausible continuations, not verified truth, and have no built-in "unknown" state. Rare facts are stored fuzzily, knowledge has a cutoff, and prompts can push them to invent an answer.

**10. How would you reduce hallucinations in a production feature?**
Ground answers with retrieval, allow "not found" in the schema, constrain outputs with enums, use tools for facts and maths, verify citations in code, add human review for high-stakes output, and track a faithfulness metric in evals.

**11. What is an embedding?**
A vector of numbers representing the meaning of a text, so that similar meanings are close together. Used for semantic search, RAG, clustering and deduplication.

**12. When would you use a reasoning model?**
For multi-step problems: planning, complex code, reconciling conflicting data, agentic tasks. Not for simple extraction or latency-critical paths. Start with low effort and raise it only when evals show a worthwhile gain.

**13. Hosted API or open-weight model for a bank?**
Usually a hosted model through the bank's cloud provider in-region, with no training on data, limited retention and minimised, redacted inputs. Self-hosted open-weight models only when data cannot leave the network, accepting lower quality and higher operations work.

**14. How do you choose a model for a new feature?**
Define the quality bar, build an eval set from real examples, run a shortlist of models across tiers, compare quality, latency and cost per completed task, and pick the cheapest one that meets the bar. Re-run when models or prompts change.

**15. Why shouldn't you ask an LLM to do arithmetic on financial data?**
Numbers tokenize unevenly and the model predicts plausible digits rather than calculating. Financial results must be exact and auditable, so let the model decide what to compute and do the computation in code or via a tool.

**16. Does the model remember previous conversations?**
No. Each request is independent. Chat memory is the application resending history, and long-term memory is the application storing and retrieving information.

**17. Is fine-tuning a good way to teach a model your company's policies?**
Usually not. Policies change and fine-tuning is poor at storing facts reliably. RAG keeps knowledge current and citable. Fine-tuning suits consistent format, tone or narrow high-volume tasks.

**18. Why might the same prompt cost a different number of tokens on two models?**
Each model family, and sometimes each version, has its own tokenizer, so the same text splits into a different number of tokens. Measure with the provider's token counter.

