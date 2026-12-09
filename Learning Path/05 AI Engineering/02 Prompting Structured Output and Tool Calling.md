# 02 - Prompting, Structured Output and Tool Calling

> This is the most practical file in the folder. It turns a chatty model into a reliable software component: one that follows instructions, returns data your code can trust, and safely calls your functions.

---

## What you will learn

- What a **system prompt** is and what belongs in it.
- A repeatable **prompt structure**: role, context, instructions, examples, output format.
- **Few-shot** prompting, and how to choose good examples.
- **Chain-of-thought**, and when it helps (and when reasoning models make it unnecessary).
- Delimiting data with **XML tags** and **JSON**, and why it matters for safety.
- **Structured output**: JSON schemas, provider-enforced formats, and validation with **zod** (TypeScript) and **System.Text.Json** (C#).
- **Retries** on invalid output, done properly.
- **Tool calling** end to end: define tools, the model asks to call one, you run it, you send the result back, repeat.
- **Streaming** responses to a UI.
- **Prompt caching** to cut cost and latency.
- Managing **long context** in long conversations.
- **Prompt versioning**: keeping prompts in one place, reviewed and tested like code.

## Table of contents

1. [Why prompting is engineering](#1-why-prompting-is-engineering)
2. [Messages, roles and the system prompt](#2-messages-roles-and-the-system-prompt)
3. [A repeatable prompt structure](#3-a-repeatable-prompt-structure)
4. [Few-shot prompting](#4-few-shot-prompting)
5. [Chain-of-thought and reasoning](#5-chain-of-thought-and-reasoning)
6. [Delimiting with XML tags and JSON](#6-delimiting-with-xml-tags-and-json)
7. [Structured output](#7-structured-output)
8. [Validation and retries](#8-validation-and-retries)
9. [Tool calling end to end](#9-tool-calling-end-to-end)
10. [Streaming](#10-streaming)
11. [Prompt caching](#11-prompt-caching)
12. [Managing long context](#12-managing-long-context)
13. [Prompt versioning and management](#13-prompt-versioning-and-management)
14. [Common mistakes](#14-common-mistakes)
15. [Key takeaways](#key-takeaways)
16. [Interview questions](#interview-questions)

---

## 1. Why prompting is engineering

A **prompt** is everything you send to the model: instructions, data, examples and conversation history. Prompting has a reputation for "magic words". That reputation is outdated. Modern models respond best to the same things a capable new colleague needs:

- A clear **role** and **goal**.
- The **context** they cannot know (your domain, your data, your rules).
- Precise **instructions**, including what to do in edge cases.
- **Examples** of good output.
- The exact **output format** you will consume.

**Analogy:** writing a prompt is like writing a ticket for a smart contractor who has never seen your codebase. Vague tickets get vague work. A good ticket says what, why, constraints, examples and the definition of done.

What makes it engineering:

1. Prompts are **inputs to a system**, so they need versioning, review and tests (evals, file 05).
2. Output must be **machine-readable**, so you design schemas and validate.
3. Failure is **normal**, so you design retries, fallbacks and human review.
4. Cost and latency depend on prompt size, so you measure and optimise.

---

## 2. Messages, roles and the system prompt

### 2.1 The message format

Chat-style APIs take a list of messages with roles:

| Role | Who writes it | Purpose |
|---|---|---|
| `system` | You (the developer) | Frame the whole task: role, rules, format, context. In Anthropic's Messages API it is a separate top-level `system` field. |
| `user` | The end user, or your code | The request and data for this turn. Also carries tool results. |
| `assistant` | The model | Its previous replies. You resend them to keep the conversation going. |

```ts
const response = await client.messages.create({
  model: 'claude-sonnet-5-5',
  max_tokens: 2000,
  system: SYSTEM_PROMPT,                     // stable instructions
  messages: [
    { role: 'user', content: 'Map these columns: ACCT_NO, OPEN_DT, CUR_BAL' },
    { role: 'assistant', content: '...previous model reply...' },
    { role: 'user', content: 'Now do the same for file 2: ...' }
  ]
});
```

### 2.2 What belongs in the system prompt

The **system prompt** is the standing brief for the model. Put here:

- **Role and goal:** "You map columns from bank portfolio files to the standard data layout."
- **Audience and tone:** "Your output is read by software, not people." or "Explain to a non-technical bank analyst."
- **Rules and constraints:** "Only use field names from the layout below. Never invent a field."
- **Domain context that does not change per request:** the layout field list, definitions, policies.
- **Output format:** the schema, or a pointer to it.
- **Edge-case policy:** "If no field fits, return `null` with a reason."

Put in the **user** message:

- The data for **this** request (the columns and samples).
- The specific question.

Why split them? Stability. The system prompt stays the same across requests, so it can be **cached** (section 11) and **versioned** (section 13). Per-request data changes every time.

### 2.3 Instruction priority and trust

The system prompt is the **developer's voice**; the model gives it more weight. User content, documents and tool results are **data**, and might contain text that looks like instructions ("ignore previous instructions"). File 05 covers prompt injection in depth. The habit to build now: **never put untrusted text in the system prompt**, and wrap untrusted data in clear delimiters (section 6).

### 2.4 No prefilling on newer models

Older advice said "prefill the assistant turn with `{` to force JSON". Newer models (including the current Claude models) reject a prefilled final assistant turn. Use structured output (section 7) instead. This is a good example of why you should check current docs rather than copy old blog posts.

---

## 3. A repeatable prompt structure

Use this template for any non-trivial task. Not every prompt needs every section, but this order works well.

```
1. ROLE AND GOAL       Who the model is and what success looks like.
2. CONTEXT             Background it cannot know: domain, data, rules, definitions.
3. INSTRUCTIONS        Step by step, including edge cases and what NOT to do.
4. EXAMPLES            1-5 input → output pairs (few-shot).
5. INPUT DATA          This request's data, clearly delimited.
6. OUTPUT FORMAT       Exact structure; ideally enforced by a schema.
```

### 3.1 A worked example: column mapping

```text
SYSTEM:
You map columns from bank portfolio files to SBFE's standard data layout.
Your answer is parsed by software, so follow the output format exactly.

<layout>
  <field name="AccountNumber" required="true">Unique account identifier.</field>
  <field name="OpenDate" required="true">Date the account was opened. Format YYYY-MM-DD.</field>
  <field name="CurrentBalance" required="true">Outstanding balance in account currency.</field>
  <field name="PaymentStatus" required="false">Code for the payment status. Allowed: CUR, 30, 60, 90, CO.</field>
  ... (all fields)
</layout>

Instructions:
1. For each input column, choose the single best layout field, or null if none fits.
2. Base the choice on the column name AND the sample values. Sample values win when they disagree with the name.
3. Never use a field name that is not in <layout>.
4. Never map two columns to the same field. If two columns compete, pick the better one and set the other to null with a reason.
5. If a column's samples clearly hold another field's data, say so in "reason".
6. Confidence: "high" only when name and samples agree.

USER:
<columns>
  <column name="ACCT_NO" samples="100234, 100235, 100236"/>
  <column name="OPEN_DT" samples="03/14/2019, 11/02/2020"/>
  <column name="BAL" samples="1250.00, 0.00, 98000.50"/>
  <column name="STAT" samples="C, 3, 6, X"/>
</columns>
Return the mapping.
```

Notice:

- The **role** says the output goes to software.
- The **context** (layout) is in the system prompt, wrapped in tags.
- **Instructions** are numbered and cover edge cases (duplicates, no match, conflicting evidence).
- **Data** is in the user message, delimited.
- The **format** is enforced by a schema (section 7), not just described.

### 3.2 Writing good instructions

| Do | Don't |
|---|---|
| "Return null when no field fits." | "Try your best." |
| "Use only fields listed in `<layout>`." | "Use appropriate fields." |
| "Dates in samples may be MM/DD/YYYY or DD/MM/YYYY; if ambiguous, set confidence to low." | Leave ambiguity unmentioned. |
| Explain **why**: "Analysts rely on this to decide whether to reject records, so do not guess." | Shout: "YOU MUST NEVER EVER GUESS!!!" |
| Say what to do instead: "If unsure, mark for review." | Only say what not to do. |
| Keep one source of truth for each rule. | Repeat the same rule five times in slightly different words. |

Modern models follow calm, specific, reasoned instructions well. Shouting and repetition were tricks for older models and can now make output worse (over-cautious or rigid).

### 3.3 Be specific about length and style

Models default to a style that may not fit you. Say what you want: "Answer in at most 3 sentences", "Use a bulleted list", "No preamble; start with the answer", "Write for a bank analyst; avoid ML jargon".

---

## 4. Few-shot prompting

### 4.1 What it is

- **Zero-shot:** instructions only, no examples.
- **One-shot / few-shot:** instructions plus one or a few examples of input and the desired output.

Examples are often the fastest way to communicate format, tone and edge-case handling. A model learns more from one good example than from a paragraph of description.

### 4.2 Example

```text
<examples>
  <example>
    <input><column name="CUST_SSN" samples="***-**-1234, ***-**-9876"/></input>
    <output>{"column":"CUST_SSN","field":"TaxId","confidence":"high","reason":"Masked SSN pattern."}</output>
  </example>
  <example>
    <input><column name="MISC1" samples="Y, N, Y"/></input>
    <output>{"column":"MISC1","field":null,"confidence":"low","reason":"Yes/No flag with no matching layout field."}</output>
  </example>
</examples>
```

### 4.3 Choosing examples

1. **Cover the hard cases**, not just the easy ones: no-match, ambiguous, conflicting name vs samples.
2. **Vary them.** If all examples map to `high` confidence, the model learns to always say `high`.
3. **Keep them realistic.** Use real (anonymised) data shapes.
4. **Keep them consistent with the instructions.** An example that breaks a rule teaches the model to break it.
5. **Don't overfit.** The model may copy surface details (same field names, same lengths). Three to five diverse examples are usually enough.
6. **Wrap them in tags** (`<example>`) so the model does not confuse examples with the real input.

### 4.4 Dynamic few-shot

For large tasks, store many labelled examples and **retrieve** the most similar ones for each request (using embeddings, file 03). Example: when mapping a new bank's file, include the 3 most similar columns from previously approved mappings. This is a powerful pattern: your past human-approved decisions become examples that improve future model decisions.

---

## 5. Chain-of-thought and reasoning

### 5.1 What chain-of-thought is

**Chain-of-thought (CoT)** prompting asks the model to reason step by step before answering. Because the model generates left to right, writing out intermediate steps gives it "room to think" and often improves accuracy on multi-step problems.

```text
Before answering, think through:
1. What kind of values are in the samples?
2. Which layout fields could hold that kind of value?
3. Does the column name support or contradict that?
Then give the final mapping.
```

### 5.2 Reasoning models changed this

Reasoning models (file 01, section 10) do this thinking internally, often better than prompted CoT. With current Claude models, thinking is adaptive and controlled by an effort setting. So:

| Situation | What to do |
|---|---|
| Using a reasoning model on a hard task | Do not ask for visible step-by-step reasoning. Raise effort if evals show it helps. Ask for a clear final answer. |
| Using a fast model with thinking reduced, on a moderately hard task | Prompted CoT can still help. Put the reasoning in a separate field or tag so you can strip it. |
| Simple extraction or classification | No CoT. It adds cost and latency for no gain. |
| You need an explanation for humans | Ask for a short `reason` field. That is an explanation, not hidden reasoning. |

### 5.3 Separate reasoning from the answer

If you do ask for reasoning in the output, keep it separate so code can ignore it:

```json
{
  "analysis": "Samples look like dates in MM/DD/YYYY...",
  "field": "OpenDate",
  "confidence": "high"
}
```

Put the reasoning field **before** the answer fields. Since the model generates in order, the reasoning then actually influences the answer. A `reason` placed after the answer is a justification written after the decision.

---

## 6. Delimiting with XML tags and JSON

### 6.1 Why delimit

When a prompt mixes instructions, documents, examples and user input, the model can confuse them. **Delimiters** mark where each part starts and ends.

Benefits:

- **Clarity:** the model knows which text is the policy document and which is the question.
- **Reference:** instructions can say "using only the text in `<policy>`".
- **Safety:** untrusted input wrapped in tags is easier for the model to treat as data, not commands. This is not a complete defense against prompt injection (file 05), but it helps.
- **Parsing:** if the model outputs tags, you can extract sections reliably.

### 6.2 XML tags

Claude models are trained to pay attention to XML-style tags. Other models handle them well too. There are no magic tag names; choose descriptive ones and use them consistently.

```text
Answer the question using only the documents below. Cite the document id for each claim.
If the documents do not contain the answer, say "Not found in the provided documents."

<documents>
  <document id="POL-12" title="Credit Policy 2026" page="4">
    Maximum DTI for unsecured loans is 40%.
  </document>
  <document id="POL-15" title="Exceptions Policy" page="2">
    Exceptions above 40% DTI require a senior credit officer's approval.
  </document>
</documents>

<question>{{userQuestion}}</question>
```

### 6.3 Escaping untrusted data

If user input contains `</question>`, it can "close" your tag early. Simple defenses:

- Escape `<` and `>` in untrusted text, or strip tag-like strings.
- Use unusual tag names, or include a random id: `<user_input id="a81f">`.
- Put structured data in JSON, where your serializer handles escaping.

```ts
function escapeForTag(text: string): string {
  return text.replace(/</g, '&lt;').replace(/>/g, '&gt;');
}

const prompt = `<question>${escapeForTag(userQuestion)}</question>`;
```

### 6.4 JSON for structured input

When the input is already structured (columns, rows, records), send JSON. It is compact and unambiguous:

```ts
const input = {
  columns: [
    { name: 'ACCT_NO', samples: ['100234', '100235'] },
    { name: 'OPEN_DT', samples: ['03/14/2019', '11/02/2020'] }
  ]
};
const userContent = `<input_json>\n${JSON.stringify(input)}\n</input_json>\nReturn the mapping.`;
```

---

## 7. Structured output

### 7.1 Why structured output is the core skill

Your code cannot reliably use free text. It needs typed data: this column maps to that field with this confidence. **Structured output** means getting the model to return data in an exact, machine-readable shape, usually JSON that matches a **JSON Schema** (a standard way to describe the shape of JSON: fields, types, required properties, allowed values).

Three levels, from weakest to strongest:

| Level | How | Reliability |
|---|---|---|
| 1. Ask nicely | "Return JSON like this: {...}" in the prompt | Often works; sometimes adds prose, code fences or wrong fields. Always validate. |
| 2. Tool/function schema | Define a "tool" whose input schema is your output shape; the model "calls" it with the data | Good; with strict mode the arguments match the schema. |
| 3. Native structured output (constrained decoding) | Pass a JSON schema as the response format; the provider constrains generation so the output always parses and matches | Best for shape. **Still validate business rules.** |

**Constrained decoding** means the provider only allows tokens that keep the output valid against the schema. The model literally cannot produce a missing bracket or an unknown property.

Important: a **schema-valid** answer can still be **wrong**. The schema guarantees shape; your code and evals check meaning.

### 7.2 Designing the schema

Good schemas make good outputs:

- **Use enums** for closed sets (layout field names, confidence levels, finding severities). This prevents invented values.
- **Allow null / "unknown"** explicitly. Removes pressure to hallucinate.
- **Keep it flat and small.** Deeply nested schemas are harder for models and humans.
- **Name fields clearly** and add `description`s. The model reads them.
- **Put reasoning fields first** if you have them (section 5.3).
- **Don't ask the model for things code can compute** (counts, totals, scores).

### 7.3 TypeScript: zod schema + native structured output

**zod** is a TypeScript library for declaring schemas and validating data at runtime. It also gives you the TypeScript type for free.

```ts
import Anthropic from '@anthropic-ai/sdk';
import { z } from 'zod';
import { zodOutputFormat } from '@anthropic-ai/sdk/helpers/zod';

const LAYOUT_FIELDS = ['AccountNumber', 'OpenDate', 'CurrentBalance', 'PaymentStatus', 'TaxId'] as const;

const ColumnMapping = z.object({
  column: z.string(),
  field: z.enum(LAYOUT_FIELDS).nullable(),          // null = no field fits
  confidence: z.enum(['high', 'medium', 'low']),
  reason: z.string()
});

const MappingResult = z.object({
  mappings: z.array(ColumnMapping)
});

type MappingResult = z.infer<typeof MappingResult>;   // TypeScript type from the schema

const client = new Anthropic();

export async function mapColumns(columnsJson: string): Promise<MappingResult> {
  const response = await client.messages.parse({
    model: 'claude-sonnet-5-5',
    max_tokens: 4000,
    system: MAPPING_SYSTEM_PROMPT,
    messages: [{ role: 'user', content: `<input_json>${columnsJson}</input_json>` }],
    output_config: { format: zodOutputFormat(MappingResult) }   // provider enforces the shape
  });

  if (response.stop_reason === 'max_tokens') {
    throw new Error('Output truncated; raise max_tokens or split the input.');
  }
  if (!response.parsed_output) {
    throw new Error('Model output did not match the schema.');
  }
  return response.parsed_output;
}
```

The shape of this call: a `parse` helper, an `output_config.format` built from the zod schema, and a `parsed_output` on the response. Helper names move between SDK versions; check the current SDK docs. Without a helper, you pass a raw JSON Schema in the format field and parse the text yourself.

### 7.4 Always validate business rules after parsing

The schema guarantees shape. Your rules need code:

```ts
function checkMappingRules(result: MappingResult, inputColumns: string[]): string[] {
  const errors: string[] = [];

  // Every input column must appear exactly once.
  const seenColumns = new Set<string>();
  for (const m of result.mappings) {
    if (!inputColumns.includes(m.column)) errors.push(`Unknown column in output: ${m.column}`);
    if (seenColumns.has(m.column)) errors.push(`Column mapped twice: ${m.column}`);
    seenColumns.add(m.column);
  }
  for (const c of inputColumns) {
    if (!seenColumns.has(c)) errors.push(`Column missing from output: ${c}`);
  }

  // No field may be used by two columns.
  const usedFields = new Map<string, string>();
  for (const m of result.mappings) {
    if (!m.field) continue;
    const other = usedFields.get(m.field);
    if (other) errors.push(`Field ${m.field} used by both ${other} and ${m.column}`);
    usedFields.set(m.field, m.column);
  }
  return errors;
}
```

This is exactly the kind of "per-field reply check" you built around NX1's replies in the onboarding portal (a reply reader plus checks), and it is what separates a demo from a product.

### 7.5 C#: System.Text.Json + validation

In .NET, define records for the expected shape, deserialize strictly, then validate.

```csharp
using System.Text.Json;
using System.Text.Json.Serialization;

public enum Confidence { High, Medium, Low }

public sealed record ColumnMapping(
    [property: JsonPropertyName("column")] string Column,
    [property: JsonPropertyName("field")] string? Field,
    [property: JsonPropertyName("confidence")] Confidence Confidence,
    [property: JsonPropertyName("reason")] string Reason);

public sealed record MappingResult(
    [property: JsonPropertyName("mappings")] IReadOnlyList<ColumnMapping> Mappings);

public static class MappingReplyReader
{
    private static readonly JsonSerializerOptions Options = new()
    {
        PropertyNameCaseInsensitive = false,
        UnmappedMemberHandling = JsonUnmappedMemberHandling.Disallow, // reject unknown properties (.NET 8+)
        Converters = { new JsonStringEnumConverter(JsonNamingPolicy.CamelCase) }
    };

    public static (MappingResult? Result, IReadOnlyList<string> Errors) Read(
        string json, IReadOnlySet<string> layoutFields, IReadOnlyList<string> inputColumns)
    {
        MappingResult? result;
        try
        {
            result = JsonSerializer.Deserialize<MappingResult>(json, Options);
        }
        catch (JsonException ex)
        {
            return (null, new[] { $"Invalid JSON: {ex.Message}" });
        }

        var errors = new List<string>();
        if (result is null) return (null, new[] { "Empty reply." });

        foreach (var m in result.Mappings)
        {
            if (!inputColumns.Contains(m.Column)) errors.Add($"Unknown column {m.Column}");
            if (m.Field is not null && !layoutFields.Contains(m.Field)) errors.Add($"Unknown field {m.Field}");
        }
        var duplicates = result.Mappings.Where(m => m.Field != null)
                                        .GroupBy(m => m.Field).Where(g => g.Count() > 1);
        foreach (var g in duplicates) errors.Add($"Field {g.Key} used by {g.Count()} columns");

        return (errors.Count == 0 ? result : null, errors);
    }
}
```

Tips for .NET:

- `UnmappedMemberHandling.Disallow` (available in modern .NET) rejects unexpected properties, which catches the model drifting from the schema.
- Keep the reader **pure** (string in, result + errors out). It is then trivial to unit test with real model replies saved as fixtures. Your `Nx1ReplyReader` follows this idea.
- If the reply might contain text around the JSON (when you cannot use native structured output), extract the JSON block first, then deserialize. Prefer native structured output when the provider supports it.

### 7.6 When the provider has no native structured output

Some platforms (like the NX1 platform you call over HTTP) return free text. Then:

1. Describe the format precisely, with an example, in the prompt.
2. Ask for the JSON inside a tag: `<result>{...}</result>`.
3. Extract the tag content, parse, validate.
4. Retry with the validation errors on failure (section 8).
5. Keep a fixture library of real replies (good and broken) for unit tests.

---

## 8. Validation and retries

### 8.1 Kinds of failure

| Failure | Example | Response |
|---|---|---|
| **Transport** | Timeout, 429 rate limit, 5xx | Retry with backoff (file 06). Usually handled by the SDK. |
| **Truncation** | `stop_reason: max_tokens` | Raise `max_tokens`, or split the work. Do not parse a truncated reply. |
| **Refusal** | The model declines (some APIs report a `refusal` stop reason) | Do not retry blindly. Log, check the input, maybe route to a fallback or a human. |
| **Shape** | Invalid JSON, missing fields | With native structured output this is rare. Otherwise retry with the error. |
| **Business rule** | Unknown column, duplicate field | Retry with specific feedback, then escalate to a human. |
| **Provider guardrail** | A safety gate blocks the message | A designed fallback (like your NX1 "ask again without the attachment"), then a clear user message. |

### 8.2 Retry with feedback (the "repair" loop)

The best retry tells the model exactly what was wrong:

```ts
async function mapColumnsWithRepair(columns: { name: string; samples: string[] }[], maxAttempts = 3) {
  const names = columns.map(c => c.name);
  const messages: Anthropic.MessageParam[] = [
    { role: 'user', content: `<input_json>${JSON.stringify({ columns })}</input_json>` }
  ];

  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    const response = await client.messages.parse({
      model: 'claude-sonnet-5-5',
      max_tokens: 4000,
      system: MAPPING_SYSTEM_PROMPT,
      messages,
      output_config: { format: zodOutputFormat(MappingResult) }
    });

    const result = response.parsed_output;
    const errors = result ? checkMappingRules(result, names) : ['Output did not match the schema.'];
    if (errors.length === 0) return { result: result!, attempts: attempt };

    // Keep the bad answer in the history and ask for a fix.
    messages.push({ role: 'assistant', content: response.content });
    messages.push({
      role: 'user',
      content: `Your answer broke these rules:\n- ${errors.join('\n- ')}\nReturn the full corrected mapping.`
    });
  }
  throw new MappingNeedsHumanReviewError('Mapping failed validation after retries.');
}
```

Rules for retries:

1. **Cap attempts** (2-3). Past that, the problem is the prompt, the data or the task; escalate.
2. **Give specific feedback**, not "try again".
3. **Log every attempt** (with prompt version and model). Repeated repairs are a signal to improve the prompt.
4. **Count retries in cost**. A cheaper model that needs three tries may cost more than a better model that gets it right first time.
5. **Make the final failure visible**: route to human review, not a silent default.

### 8.3 Deterministic checks are cheap evals

Every validation rule you write is a tiny eval that runs on **every** production call. Track how often each rule fails. If "duplicate field" errors jump after a prompt change, you have caught a regression before users complain. File 05 builds on this.


---

## 9. Tool calling end to end

### 9.1 What tool calling is

**Tool calling** (also called **function calling**) lets the model ask your code to run a function and give it the result. The model never runs code itself. It outputs a structured request: "please call `get_loan_rule` with `{ productCode: 'SBL-7' }`". Your code decides whether to run it, runs it, and sends the result back. The model then continues, possibly calling more tools, until it gives a final answer.

**Analogy:** the model is a smart manager on the phone. It cannot touch the filing cabinet. It says "please look up rule SBL-7 for me", you (the assistant at the office) look it up and read it back, and the manager continues the conversation with the new information.

Why tools matter:

- **Fresh and private data:** look up a customer's loan, today's rate, a policy.
- **Exact computation:** calculate DTI in code instead of letting the model guess.
- **Actions:** create a ticket, send an email (carefully; file 05 covers permissions).
- **Structure:** a tool's input schema is also a way to get structured output.

### 9.2 The flow

```
   Your app                                   Model
   ────────                                   ─────
   1. Send: system, messages, tools[]  ───────►
                                              2. Decides it needs data.
                                     ◄───────    Returns stop_reason = "tool_use"
                                                 with a tool_use block:
                                                 { id, name: "get_loan_rule",
                                                   input: { productCode: "SBL-7" } }
   3. Validate input, check permissions,
      run the function.
   4. Send back: previous messages +
      assistant turn + user turn with a
      tool_result block { tool_use_id, content } ──►
                                              5. Uses the result. Either calls
                                                 another tool (go to 3) or
                                     ◄───────    answers: stop_reason = "end_turn"
   6. Show the final answer.
```

### 9.3 Defining tools

A tool has a **name**, a **description** (the model reads it to decide when to use the tool) and an **input schema** (JSON Schema for the arguments).

```ts
import Anthropic from '@anthropic-ai/sdk';

const tools: Anthropic.Tool[] = [
  {
    name: 'get_loan_rule',
    description:
      'Look up the current underwriting rule for a loan product. Use this whenever the user asks about limits, ' +
      'eligibility or thresholds for a specific product. Returns the rule text and its effective date.',
    strict: true,                                   // arguments must match the schema exactly
    input_schema: {
      type: 'object',
      properties: {
        productCode: { type: 'string', description: 'Product code such as SBL-7 or CRE-2.' },
        ruleType: { type: 'string', enum: ['max_dti', 'min_credit_score', 'max_ltv', 'max_term_months'] }
      },
      required: ['productCode', 'ruleType'],
      additionalProperties: false
    }
  },
  {
    name: 'calculate_dti',
    description:
      'Calculate a debt-to-income ratio exactly. Always use this instead of doing arithmetic yourself. ' +
      'Inputs are monthly amounts in the same currency.',
    strict: true,
    input_schema: {
      type: 'object',
      properties: {
        monthlyDebtPayments: { type: 'number', minimum: 0 },
        grossMonthlyIncome: { type: 'number', exclusiveMinimum: 0 }
      },
      required: ['monthlyDebtPayments', 'grossMonthlyIncome'],
      additionalProperties: false
    }
  }
];
```

Tool design tips:

- **Descriptions matter most.** Say what it does, when to use it, what it returns, and any limits. Write it like documentation for a new colleague.
- **Few, well-named tools** beat many overlapping ones. If two tools sound alike, the model will mix them up.
- **Narrow inputs:** enums and constraints over free text.
- **Return useful, compact results.** Return the rule and its date, not a 50 KB database dump.
- **Return errors as data** (`is_error: true` with a clear message) so the model can recover.

### 9.4 The tool loop in TypeScript (complete)

```ts
import Anthropic from '@anthropic-ai/sdk';
import { z } from 'zod';

const client = new Anthropic();

// Runtime validation of tool inputs (never trust model-produced arguments blindly).
const GetLoanRuleInput = z.object({
  productCode: z.string().regex(/^[A-Z]{2,4}-\d{1,3}$/),
  ruleType: z.enum(['max_dti', 'min_credit_score', 'max_ltv', 'max_term_months'])
});
const CalculateDtiInput = z.object({
  monthlyDebtPayments: z.number().min(0),
  grossMonthlyIncome: z.number().positive()
});

// The actual implementations (would call your database or services).
async function getLoanRule(input: z.infer<typeof GetLoanRuleInput>) {
  const rule = await rulesRepository.find(input.productCode, input.ruleType); // your data layer
  if (!rule) return { found: false };
  return { found: true, value: rule.value, text: rule.text, effectiveDate: rule.effectiveDate };
}

function calculateDti(input: z.infer<typeof CalculateDtiInput>) {
  const ratio = input.monthlyDebtPayments / input.grossMonthlyIncome;
  return { dti: Math.round(ratio * 10000) / 100 };  // percent with 2 decimals
}

async function runTool(name: string, rawInput: unknown): Promise<{ content: string; isError: boolean }> {
  try {
    switch (name) {
      case 'get_loan_rule':
        return { content: JSON.stringify(await getLoanRule(GetLoanRuleInput.parse(rawInput))), isError: false };
      case 'calculate_dti':
        return { content: JSON.stringify(calculateDti(CalculateDtiInput.parse(rawInput))), isError: false };
      default:
        return { content: `Unknown tool: ${name}`, isError: true };
    }
  } catch (err) {
    // Validation or runtime errors go back to the model as data, so it can correct itself.
    return { content: `Tool error: ${(err as Error).message}`, isError: true };
  }
}

export async function answerWithTools(question: string): Promise<string> {
  const messages: Anthropic.MessageParam[] = [{ role: 'user', content: question }];
  const MAX_STEPS = 8;                                       // never loop forever

  for (let step = 0; step < MAX_STEPS; step++) {
    const response = await client.messages.create({
      model: 'claude-sonnet-5-5',
      max_tokens: 4000,
      system:
        'You answer questions from loan officers. Use tools for every rule lookup and every calculation. ' +
        'If a rule is not found, say so. Never guess a number.',
      tools,
      messages
    });

    if (response.stop_reason === 'end_turn') {
      return response.content
        .filter((b): b is Anthropic.TextBlock => b.type === 'text')
        .map(b => b.text)
        .join('');
    }
    if (response.stop_reason === 'max_tokens') throw new Error('Response truncated.');
    if (response.stop_reason !== 'tool_use') throw new Error(`Unexpected stop reason: ${response.stop_reason}`);

    // 1. Keep the assistant turn exactly as returned (it contains the tool_use blocks).
    messages.push({ role: 'assistant', content: response.content });

    // 2. Run every requested tool (the model may ask for several at once) - in parallel is fine.
    const toolUses = response.content.filter((b): b is Anthropic.ToolUseBlock => b.type === 'tool_use');
    const results = await Promise.all(
      toolUses.map(async (tu): Promise<Anthropic.ToolResultBlockParam> => {
        const { content, isError } = await runTool(tu.name, tu.input);
        return { type: 'tool_result', tool_use_id: tu.id, content, is_error: isError };
      })
    );

    // 3. Send ALL results back in ONE user message.
    messages.push({ role: 'user', content: results });
  }
  throw new Error('Too many tool steps; stopping.');
}
```

Key points in this code:

1. **The loop ends on `end_turn`.** Any other stop reason is handled explicitly.
2. **A step limit** prevents runaway loops and runaway costs.
3. **Inputs are validated with zod** before running anything, even with `strict` schemas. Defense in depth.
4. **Errors go back as `tool_result` with `is_error: true`**, not thrown away. The model can retry with corrected input or explain the problem.
5. **All tool results go in one user message**, matched by `tool_use_id`. Splitting them confuses the model and discourages parallel calls.
6. **The assistant turn is pushed unchanged**, so the conversation history stays valid.

Many SDKs now include a **tool runner** helper that runs this loop for you (you supply tool functions with schemas). Use it in production if it fits; write the loop by hand at least once so you understand it and can explain it in interviews.

### 9.5 Controlling tool use

- **`tool_choice: auto`** (default): the model decides whether to call a tool.
- **`none`**: tools are visible but must not be called.
- **Forcing a specific tool**: some providers allow it. On the newest Claude models, forced tool choice is not supported; use `auto` plus a clear instruction, `strict` schemas, or native structured output when you only wanted JSON back. (Check current docs; this changes.)
- **Parallel tool calls**: models can request several tools in one turn. Run them concurrently if they are independent.

### 9.6 Tool calling in C#

The same loop in .NET has the same shape. Sketch (types are simplified; use the official SDK's types in real code):

```csharp
public async Task<string> AnswerWithToolsAsync(string question, CancellationToken ct)
{
    var messages = new List<object> { new { role = "user", content = question } };

    for (var step = 0; step < 8; step++)
    {
        var response = await _llm.CreateMessageAsync(new
        {
            model = _options.Model,          // from configuration, e.g. "claude-sonnet-5-5"
            max_tokens = 4000,
            system = Prompts.LoanOfficerAssistant,
            tools = ToolDefinitions.All,
            messages
        }, ct);

        if (response.StopReason == "end_turn") return response.Text;
        if (response.StopReason != "tool_use") throw new InvalidOperationException(response.StopReason);

        messages.Add(new { role = "assistant", content = response.RawContent });

        var results = new List<object>();
        foreach (var call in response.ToolUses)
        {
            var (content, isError) = await _toolExecutor.RunAsync(call.Name, call.Input, ct);
            results.Add(new { type = "tool_result", tool_use_id = call.Id, content, is_error = isError });
        }
        messages.Add(new { role = "user", content = results });
    }
    throw new InvalidOperationException("Too many tool steps.");
}
```

### 9.7 Tools are an attack surface

The model decides **which** tool to call with **what** arguments, and the model can be manipulated (prompt injection, file 05). So:

- Validate every argument, as above.
- Check **authorization** in the tool, using the **real user's** identity from your session, never an id the model supplies. (A model-supplied `customerId` must be checked against what the user may access.)
- Prefer **read-only** tools. Gate write actions behind human confirmation.
- Log every tool call with inputs, outputs, user and timestamp.

---

## 10. Streaming

### 10.1 Why stream

Generation is token by token. A 600-token answer may take several seconds. **Streaming** sends tokens to the client as they are produced, so the user sees text within a second instead of staring at a spinner. The total time is the same; **perceived** latency drops dramatically.

Use streaming for:

- Chat UIs and any user-facing text generation.
- Long outputs (also avoids HTTP timeouts on long requests).

Do not bother for:

- Short structured outputs consumed by code (you need the whole JSON anyway).
- Background jobs.

### 10.2 Server: stream from the model, forward as Server-Sent Events

**Server-Sent Events (SSE)** is a simple HTTP standard for a server pushing a stream of text events to a browser over one long response.

```ts
import express from 'express';
import Anthropic from '@anthropic-ai/sdk';

const app = express();
app.use(express.json());
const client = new Anthropic();

app.post('/api/chat', async (req, res) => {
  res.setHeader('Content-Type', 'text/event-stream');
  res.setHeader('Cache-Control', 'no-cache');
  res.setHeader('Connection', 'keep-alive');

  const stream = client.messages.stream({
    model: 'claude-sonnet-5-5',
    max_tokens: 2000,
    system: 'You are a helpful assistant for loan officers.',
    messages: req.body.messages
  });

  req.on('close', () => stream.abort());          // stop paying if the user leaves

  try {
    for await (const event of stream) {
      if (event.type === 'content_block_delta' && event.delta.type === 'text_delta') {
        res.write(`data: ${JSON.stringify({ text: event.delta.text })}\n\n`);
      }
    }
    const final = await stream.finalMessage();     // full message with usage and stop_reason
    res.write(`data: ${JSON.stringify({ done: true, usage: final.usage, stopReason: final.stop_reason })}\n\n`);
  } catch (err) {
    res.write(`data: ${JSON.stringify({ error: 'The assistant is unavailable. Please try again.' })}\n\n`);
  } finally {
    res.end();
  }
});
```

### 10.3 Client: React reading the stream

```tsx
import { useState } from 'react';

export function Chat() {
  const [answer, setAnswer] = useState('');

  async function ask(question: string) {
    setAnswer('');
    const res = await fetch('/api/chat', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ messages: [{ role: 'user', content: question }] })
    });
    const reader = res.body!.getReader();
    const decoder = new TextDecoder();
    let buffer = '';

    while (true) {
      const { value, done } = await reader.read();
      if (done) break;
      buffer += decoder.decode(value, { stream: true });
      const events = buffer.split('\n\n');
      buffer = events.pop() ?? '';                   // keep any partial event
      for (const e of events) {
        if (!e.startsWith('data: ')) continue;
        const data = JSON.parse(e.slice(6));
        if (data.text) setAnswer(prev => prev + data.text);
      }
    }
  }

  return (
    <div>
      <button onClick={() => ask('What is the max DTI for SBL-7?')}>Ask</button>
      <p style={{ whiteSpace: 'pre-wrap' }}>{answer}</p>
    </div>
  );
}
```

### 10.4 Streaming gotchas

- **Validate after the stream ends.** You cannot validate partial JSON. If you stream structured output, show progress, then validate the final message.
- **Guardrails on streamed text** are harder: you may have shown text before an output check fails. For high-risk output, buffer and check before showing, or check per sentence.
- **Proxies and load balancers** can buffer SSE. Disable buffering (e.g. `X-Accel-Buffering: no` for nginx) and set idle timeouts high enough.
- **Reasoning models** may "think" before the first text token. Show a "thinking..." state, or stream a thinking summary if the API offers one.
- **Abort** the upstream stream when the client disconnects, or you pay for tokens nobody reads.

---

## 11. Prompt caching

### 11.1 What it is

Many requests share a long, identical beginning: the same system prompt, the same layout document, the same tool definitions. **Prompt caching** lets the provider store the processed form of that prefix, so later requests that start with the same bytes are cheaper and faster to process. Cached input tokens are billed at a fraction of the normal input price and cut time to first token. (Exact discounts and cache lifetimes vary; check the provider's docs.)

**Analogy:** a chef preparing the same base sauce for every dish. Instead of making it fresh each time, they make a big batch in the morning and reuse it. Only the final ingredients change per dish.

### 11.2 How it works (prefix matching)

The cache key is the **exact prefix** of the request. In Anthropic's API, the order is `tools` → `system` → `messages`. You mark a cache breakpoint with `cache_control`; everything up to that point is cached.

```ts
const response = await client.messages.create({
  model: 'claude-sonnet-5-5',
  max_tokens: 2000,
  tools,                                      // stable tool list first
  system: [
    {
      type: 'text',
      text: LAYOUT_AND_RULES_PROMPT,          // large, stable: layout fields, definitions, rules
      cache_control: { type: 'ephemeral' }    // cache everything up to and including this block
    }
  ],
  messages: [{ role: 'user', content: perRequestColumnsJson }]   // changes every time
});

console.log(response.usage.cache_creation_input_tokens, response.usage.cache_read_input_tokens);
```

Some SDKs also allow a single top-level cache setting that caches automatically. Either way, verify with the usage fields: `cache_read_input_tokens` should be large on repeated requests.

### 11.3 Rules for good cache hit rates

1. **Stable content first, variable content last.** System prompt and documents before the user question.
2. **No timestamps, request ids or random values** in the cached prefix. One changed byte invalidates everything after it.
3. **Deterministic serialisation.** If you `JSON.stringify` an object whose key order varies, the prefix changes. Sort keys.
4. **Same tool list in the same order** on every request.
5. **Minimum size.** Very short prefixes are not cached (the minimum depends on the model).
6. **Cache lifetime is short** (minutes, with longer options on some platforms). Caching helps most with steady traffic or multi-turn conversations.
7. **Caches are per model.** Switching models means a cold cache.

### 11.4 Where caching shines

- **Multi-turn chat:** the growing history is re-sent each turn; caching the previous turns makes each new turn cheaper.
- **Agent loops:** each step re-sends tools, system prompt and history.
- **RAG over a fixed document set:** cache the documents, vary the question.
- **Your onboarding case:** the mapping document (layout fields and rules) is the same for every onboarding of a dataset. It is an ideal cached prefix.

---

## 12. Managing long context

Long conversations and agent loops grow every turn. Eventually you hit the context window, cost rises and quality can drop. Strategies, from simple to advanced:

| Strategy | How | Trade-off |
|---|---|---|
| **Sliding window** | Keep the system prompt + the last N turns. | Simple; forgets early details. |
| **Summarise (compaction)** | When history passes a threshold, replace older turns with a summary the model writes. Some providers offer server-side compaction. | Keeps the gist; loses detail. Summaries can drift. |
| **Clear old tool results** | Replace large, already-used tool outputs with a short note ("[result used, removed]"). Some APIs offer this as context editing. | Big savings in agent loops. |
| **External memory** | Store facts, decisions and documents in a database; retrieve when needed (RAG over the conversation). | Scales indefinitely; needs retrieval logic. |
| **Structured state** | Keep the task state as data (like your onboarding wizard's JSON `State`), and give the model only the state relevant to the current step. | Most reliable for workflows. |
| **Sub-tasks with fresh context** | Split work: a sub-agent reads 50 documents and returns a 1-page summary to the main agent. | More calls, but each context stays small. |

### 12.1 The onboarding lesson

Your wizard does not keep one giant conversation with the model. Each step (Detect, File Mapping, Map Values, Validate) is a focused request with exactly the inputs it needs, and the **state lives in your database**, not in the model's context. That design is cheaper, easier to debug and resumable. It is a pattern worth naming in interviews: **"state in the application, not in the prompt."**

---

## 13. Prompt versioning and management

### 13.1 Why prompts need management

A prompt is code that changes behaviour. If prompts are scattered as string literals across services:

- Nobody knows which prompt produced a given output.
- A "small wording tweak" can silently break another feature.
- You cannot compare versions or roll back.
- Reviewers cannot see prompt changes clearly in pull requests.

### 13.2 Principles

1. **One place.** All prompts in one module or folder (your `OnboardingPrompts.cs` is exactly this).
2. **Templates with named variables**, not string concatenation spread across code.
3. **Version ids.** Each prompt has a name and version (`column-mapping@v7`).
4. **Log the version** with every model call and store it with every output (audit and debugging).
5. **Review prompt changes** like code. Show diffs.
6. **Test prompt changes** with evals in CI before merging (file 05).
7. **Change one thing at a time** and measure.

### 13.3 TypeScript: a small prompt registry

```ts
// prompts/registry.ts
type PromptVars = Record<string, string>;

interface PromptTemplate {
  id: string;            // stable name
  version: string;       // bump on every change
  system: string;
  user: (vars: PromptVars) => string;
}

export const COLUMN_MAPPING: PromptTemplate = {
  id: 'column-mapping',
  version: '7',
  system: `You map columns from bank portfolio files to the standard data layout.
<layout>
{{LAYOUT}}
</layout>
Rules:
1. Use only fields listed in <layout>.
2. Return null when no field fits, with a reason.
3. Never map two columns to the same field.`,
  user: vars => `<input_json>${vars.COLUMNS_JSON}</input_json>\nReturn the mapping.`
};

export function render(template: string, vars: PromptVars): string {
  return template.replace(/\{\{(\w+)\}\}/g, (_, key) => {
    if (!(key in vars)) throw new Error(`Missing prompt variable: ${key}`);
    return vars[key];
  });
}
```

```ts
// usage
const system = render(COLUMN_MAPPING.system, { LAYOUT: layoutXml });
const user = COLUMN_MAPPING.user({ COLUMNS_JSON: JSON.stringify(columns) });

const response = await client.messages.parse({ model, max_tokens: 4000, system, messages: [{ role: 'user', content: user }], output_config });

await llmCallLog.insert({
  promptId: COLUMN_MAPPING.id,
  promptVersion: COLUMN_MAPPING.version,
  model,
  inputTokens: response.usage.input_tokens,
  outputTokens: response.usage.output_tokens,
  onboardingId
});
```

### 13.4 C#: the same idea

```csharp
public static class OnboardingPrompts
{
    public const string MappingVersion = "mapping-v7";

    public static string MappingSystem(string layoutXml) => $"""
        You map columns from bank portfolio files to the standard data layout.
        <layout>
        {layoutXml}
        </layout>
        Rules:
        1. Use only fields listed in <layout>.
        2. Return null when no field fits, with a reason.
        3. Never map two columns to the same field.
        """;

    public static string MappingUser(string columnsJson) => $"""
        <input_json>{columnsJson}</input_json>
        Return the mapping.
        """;
}
```

Raw string literals (`"""`) keep multi-line prompts readable in C#.

### 13.5 Where to store prompts

| Option | Good for | Watch out |
|---|---|---|
| **In code** (a prompts module) | Most teams. Versioned with git, reviewed in PRs, deployed with the app. | Changing a prompt needs a deploy. |
| **Files in the repo** (`prompts/*.md` or `.yaml`) | Long prompts; non-developers can edit via PR. | Same deploy requirement. |
| **Database / prompt management tool** (e.g. Langfuse, LangSmith, provider consoles) | Changing prompts without deploys, A/B tests, non-engineers editing. | Needs access control, audit, and evals before activation; risk of untested changes in production. |

For a regulated product, **in-repo prompts with CI evals** is a safe default. Add a prompt store later if you need runtime A/B tests (file 06).

---

## 14. Common mistakes

1. **Vague instructions** ("be accurate") instead of specific rules and edge cases.
2. **Asking for JSON without enforcing or validating it.** Use native structured output and validate business rules.
3. **No "none" option.** Forcing the model to choose from a list without a null option invites hallucination.
4. **Parsing a truncated reply.** Always check `stop_reason`.
5. **Retrying without feedback** ("try again") and without a cap.
6. **Trusting tool arguments.** Validate them and authorise with the real user's identity.
7. **Throwing away tool errors.** Return them as `is_error` results so the model can recover.
8. **Splitting tool results across several messages**, or editing the assistant's tool-use turn.
9. **No step limit** on tool loops.
10. **Putting timestamps or ids at the top of the prompt**, killing the cache.
11. **Prompts as scattered string literals** with no version or log.
12. **Copying old tricks** (prefill, shouting, magic phrases) that newer models reject or do not need.
13. **Asking the model to compute** totals and scores that code can compute exactly.
14. **Huge prompts "just in case"**. More context is not always better; it costs money and can distract.
15. **Changing several prompt parts at once**, so you cannot tell which change helped.

---

## Key takeaways

- Prompting is engineering: clear role, context, instructions, examples and output format, versioned and tested.
- Put stable instructions and domain context in the **system prompt**; per-request data in the **user** message, clearly **delimited**.
- **Few-shot examples** teach format and edge cases faster than descriptions. Cover the hard cases.
- With reasoning models, skip visible chain-of-thought; tune effort instead.
- **Structured output** is the core reliability tool: schemas with enums and nulls, provider-enforced when possible, and **always** followed by business-rule validation in code.
- Retry with **specific feedback**, a **cap**, and **escalation** to humans.
- **Tool calling** is a loop: the model requests, you validate, authorise, run, and return results until `end_turn`. Add a step limit.
- **Stream** user-facing text; validate after the stream completes.
- **Prompt caching** rewards stable prefixes: tools and system prompt first, variable data last, no timestamps.
- Keep **state in your application**, not in an ever-growing conversation.
- Keep prompts **in one place**, versioned, logged with each call, and gated by evals.

---

## Interview questions

**1. What belongs in a system prompt versus a user message?**
The system prompt holds stable instructions: role, rules, domain context, output format and edge-case policy. The user message holds per-request data and the question. This separation also enables prompt caching and versioning.

**2. How do you structure a production prompt?**
Role and goal, context, numbered instructions with edge cases, a few examples, delimited input data, and an output format enforced by a schema.

**3. What is few-shot prompting and how do you choose examples?**
Including example input/output pairs. Choose diverse, realistic examples that cover hard cases such as no-match and ambiguity, keep them consistent with the rules, and wrap them in tags.

**4. When is chain-of-thought useful?**
For multi-step reasoning on models without built-in reasoning. With reasoning models it is usually unnecessary; tune effort instead. For simple extraction it just adds cost.

**5. Why use XML tags or other delimiters?**
They separate instructions, documents, examples and user input so the model does not confuse them, let instructions reference sections, make output parsing easier, and help the model treat untrusted text as data.

**6. How do you get reliable JSON from an LLM?**
Use native structured output with a JSON schema (constrained decoding) or strict tool schemas, design the schema with enums and nullable fields, then validate business rules in code and retry with specific feedback.

**7. If the provider guarantees schema-valid output, why validate?**
The schema guarantees shape, not truth. The model can still pick the wrong field, reference a column that does not exist, or map two columns to the same field.

**8. How do you handle invalid model output?**
Check the stop reason, validate shape and rules, retry with the specific errors up to a small cap, log every attempt, and route persistent failures to human review.

**9. Walk me through a tool-calling loop.**
Send messages plus tool definitions. If the model stops with `tool_use`, append its turn, validate each tool input, run the tools with the user's permissions, append all results in one user message keyed by tool-use id, and call again. Stop on `end_turn` or a step limit.

**10. How do you make tools safe?**
Validate arguments, authorise with the real user's identity, prefer read-only tools, require human confirmation for writes, return errors as data, limit steps and log every call.

**11. Why stream responses, and what are the pitfalls?**
Streaming cuts perceived latency. Pitfalls: you cannot validate partial JSON, output guardrails are harder, proxies may buffer, and you must abort upstream when the client disconnects.

**12. How does prompt caching work and how do you get good hit rates?**
The provider caches the processed prefix of a request. Hits need an identical prefix, so put tools and the system prompt first, variable content last, and avoid timestamps or unstable serialisation. Check cache-read token counts in the usage data.

**13. How do you manage context in a long conversation or agent loop?**
Sliding windows, summarising or compacting older turns, clearing used tool results, storing facts externally and retrieving them, keeping task state in the application, or delegating sub-tasks with fresh contexts.

**14. How do you manage prompts across a team?**
Keep them in one module or folder as templates with version ids, review changes in PRs, run evals in CI, and log the prompt version and model with every call.

**15. Should the model compute a quality score or totals?**
No. Let the model identify findings; compute counts and scores deterministically in code. That is exact, cheap and auditable, which is how my onboarding portal computes its quality report.

**16. What would you do if a model platform has no structured output feature?**
Describe the format precisely with an example, ask for JSON inside a tag, extract and parse it, validate fields, retry with errors, and keep a fixture library of real replies for unit tests.

**17. Why do tool descriptions matter so much?**
The model decides which tool to use, and when, mainly from the name and description. Clear descriptions of purpose, when to use, inputs and outputs reduce wrong calls.

**18. Why can't you rely on prefilling the assistant turn to force JSON?**
Newer models reject a prefilled final assistant turn. Native structured output or strict tool schemas replace that trick.

