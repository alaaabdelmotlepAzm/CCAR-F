# Claude Certified Architect: Study Reference

**Covers 8 task statements:** 1.5, 1.7, 2.2, 4.2, 4.3, 4.4, 5.1, 5.4

> This is not the whole exam. The "How it may be asked" lines and the practice questions are my own, based on the task wording. Check the official exam guide for the real format and content.

## How to review with this file
1. Read the **Big picture** table.
2. For each task, read the idea, then cover the **Do this** column of the mistakes table and guess it.
3. Read **Similar things** and **Keywords**.
4. Do the **Practice questions** without looking at the answers.

## Big picture

| Task | The question it answers | Short answer |
|---|---|---|
| 1.5 Hooks | How do I enforce a rule or clean tool data? | Run my own code around tool calls |
| 1.7 Sessions | How do I continue or branch earlier work? | Resume, fork, or start fresh |
| 2.2 MCP errors | How should a tool report a failure? | Say what failed and if a retry helps |
| 4.2 Few-shot | How do I get consistent output and judgment? | Show 2-4 targeted examples |
| 4.3 Structured output | How do I get output in a fixed shape? | Tool use with a JSON schema |
| 4.4 Validation and retry | How do I fix bad extractions? | Check in code, then retry or flag |
| 5.1 Conversation context | How do I keep important facts in a long chat? | Keep exact facts visible, remove noise |
| 5.4 Large codebases | How do I survive a long exploration? | Save findings outside the context |

## When to use each technique

| Technique | Use it when... | Examples |
|---|---|---|
| **Trimming** | A tool returns far more than you need | 40-field `lookup_order`; large user profile API |
| **Case facts block** | Exact values must survive the whole chat | Promised refund of $247.50; order IDs for 3 open complaints |
| **Summary first + headers** | A long combined input hides things | 6 subagent reports to synthesize; review results from 20 files |
| **Structured subagent output** | Another agent will use the results | Market research with dates and sources; security findings with file, line, severity |
| **Scratchpad file** | You will need findings later | Architecture notes on a new codebase; list of suspects while debugging |
| **Subagent** | Exploring creates a lot of noise | "Find all test files"; "Trace refund flow dependencies" |
| **`/compact`** | Context is filling up (save findings first) | Huge `grep` output; long test logs |
| **State manifest** | A workflow may crash and resume | 2-hour multi-agent research; migrating 500 files in batches |
| **`PreToolUse` hook** | An action must be blocked or changed | Refund over $500; `DROP TABLE` on production |
| **`PostToolUse` hook** | Results need cleaning every time | Unix time to ISO 8601; status `2` to `"shipped"` |
| **Structured MCP error** | A tool fails and the agent must choose what to do | Timeout (retry); no permission (escalate) |
| **Few-shot** | Output or judgment is inconsistent | Review comment format; extracting "a pinch of salt" |
| **Tool use + strict schema** | Code will read the output, so the shape must be right | Invoice extraction; ticket classification |
| **`tool_choice: auto`** | A tool is needed only sometimes | Support chatbot with `lookup_order` |
| **`tool_choice: any`** | A tool is required, but the model must choose | Unknown file: invoice, contract or receipt |
| **Forced tool** | One specific tool must run first | `extract_metadata` before enrichment |
| **Nullable field** | The data may be missing | PO number; author name |
| **Code validation** | The shape is right but the meaning may be wrong | Items don't match the total; end date before start date |
| **Retry with error feedback** | The model made a fixable mistake | Wrong date format; value in the wrong field |
| **Flag for review** | The source is wrong or contradicts itself | 30 days on page 1, 60 days on page 8; wrong printed total |
| **`detected_pattern`** | Developers keep dismissing findings | Noisy `unused_variable` rule |
| **`--resume`** | The old context is still valid | Continue yesterday's bug investigation on the same code |
| **`fork_session`** | You want to try two paths | Unit vs integration test strategy; two refactoring designs |
| **New session + summary** | Old tool results are stale | Big refactor merged overnight; database schema changed |

---

# 1.5 Agent SDK hooks

**Idea:** A hook is your own code that runs before or after a tool call. The model cannot skip it.

**بالعربي:** كود بتاعك بيشتغل قبل أو بعد الـ tool، والموديل ما يقدرش يتخطاه.

**Analogy:** A "no knives" sign is a prompt. The airport scanner is a hook.

## Key points

| Hook | When it runs | What you use it for |
|---|---|---|
| `PreToolUse` | Before the tool runs | Block or change the call |
| `PostToolUse` | After the tool returns | Change the result before the model reads it |

- A **prompt** is probabilistic: the model usually follows it.
- A **hook** is deterministic: the rule runs every time.
- Use hooks for money, security and compliance. Use prompts for tone and style.

## Example

```ts
// PreToolUse: block refunds over $500 and give another path
if (amount > 500) return { hookSpecificOutput: {
  hookEventName: "PreToolUse",
  permissionDecision: "deny",
  permissionDecisionReason: "Over $500 needs a human. Use escalate_to_human." } };

// PostToolUse: make formats consistent
return { hookSpecificOutput: {
  hookEventName: "PostToolUse",
  updatedToolOutput: { ...r,
    createdAt: new Date(r.createdAt * 1000).toISOString(), // Unix seconds
    status: STATUS[r.status] ?? "unknown" } } };

// Register
hooks: {
  PreToolUse:  [{ matcher: "mcp__shop__process_refund", hooks: [limitRefunds] }],
  PostToolUse: [{ matcher: "mcp__shop__get_order",      hooks: [normalize] }],
}
```

## The common mistakes

| Mistake | Why it's bad | Do this |
|---|---|---|
| Writing "NEVER refund over $500" in the prompt only | The model can still do it sometimes | Block it with a `PreToolUse` hook |
| Using `PostToolUse` to block an action | The action already happened | Block before the call with `PreToolUse` |
| Denying without a reason or next step | The agent is stuck or tries again | Name the other path, such as escalation |
| Asking the model to convert every date format | It costs tokens and can be wrong | Normalize in a `PostToolUse` hook |

**How it may be asked:** "The prompt says verify identity first, but this fails 3% of the time. What is the best fix?" Answer: a programmatic gate or hook.

---

# 1.7 Session state, resumption and forking

**Idea:** Resume continues a conversation. Fork copies it to try another path. A fresh session with a summary drops outdated data.

**بالعربي:** resume تكمل، fork تتفرع وتجرب طريق تاني، fresh تبدأ نضيف بملخص.

**Analogy:** Like git: continue your branch, create a new branch, or start from a clean checkout with notes.

## Which one do I use?

| Situation | Choice |
|---|---|
| The old context is still correct | Resume |
| A few files changed | Resume and name the changed files |
| Many files changed, old tool results are wrong | New session with a structured summary |
| Compare two approaches from the same analysis | Fork |

## Example

```bash
claude --resume auth-investigation                  # continue a named session
claude --resume auth-investigation --fork-session   # branch from it
```

```text
Since last session I changed auth/token.ts (added refresh logic).
Re-read that file and update your analysis. Do not explore everything again.
```

- In the Agent SDK: `resume` with `forkSession` (TypeScript) or `fork_session` (Python).
- A fork copies the **conversation**, not the **files**. If both branches edit code, use separate git worktrees.

## The common mistakes

| Mistake | Why it's bad | Do this |
|---|---|---|
| Resuming after a big refactor | The agent trusts old file contents | Start fresh with a structured summary |
| Saying only "some code changed" | The agent must guess or re-read everything | Name the files and what changed |
| Forking to fix a forgetful session | The fork copies the same noisy history | Use a scratchpad and subagents |
| Thinking a fork isolates file edits | Both branches can change the same files | Use separate git worktrees |

**How it may be asked:** You analyzed a service yesterday and it changed overnight. Or you want to compare two testing strategies.

---

# 2.2 Structured error responses for MCP tools

**Idea:** An error must tell the agent what happened and what to do next.

**بالعربي:** الـ error لازم يقول إيه اللي حصل، وأعمل إيه بعده.

**Analogy:** "Payment failed" is useless. "Card expired, use another card" leads to an action.

## The four error types

| Category | Example | Retry? | The agent should |
|---|---|---|---|
| Transient | Timeout, service down | Yes, with a limit | Wait and try again |
| Validation | Wrong order ID format | Not with the same input | Fix the input, then call again |
| Business | Refund over the policy limit | No | Explain to the customer or escalate |
| Permission | No access to the record | No | Escalate or use another path |

## Example

```ts
return { isError: true, content: [{ type: "text", text: JSON.stringify({
  errorCategory: "business",
  isRetryable: false,
  description: "Refund exceeds the $500 limit",
  customerMessage: "A team member must approve this refund." }) }] };
```

- **Empty result:** `isError: false` with `[]` means the search worked and found nothing.
- **Access failure:** `isError: true` means the search did not work.
- The task text uses both `isRetryable` and `retriable`. The meaning is the same.

## Subagents and errors
1. The subagent retries transient errors itself.
2. If it cannot solve the error, it sends the coordinator: the error type, what it tried, and the partial results.

```json
{ "status": "partial", "errorCategory": "transient",
  "attempted": "search 2026 orders, 3 tries",
  "partialResults": "2025 orders: 12 found", "missing": "2026 orders" }
```

## The common mistakes

| Mistake | Why it's bad | Do this |
|---|---|---|
| "Operation failed" | The coordinator can't choose an action | Send the category and details |
| Retrying business or permission errors | Same answer every time | Escalate or explain |
| `[]` when the call failed | Looks like "no orders exist" | Return an error |
| One failure stops everything | Good results are lost | Return partial results |

**How it may be asked:** A tool times out and returns an empty list. Or an agent keeps retrying a policy violation.

---

# 4.2 Few-shot prompting

**Idea:** Do not only describe what you want. Show 2-4 examples of hard cases, with the reason for each choice.

**بالعربي:** ما توصفش بس، وري الموديل أمثلة للحالات الصعبة ومعاها السبب.

**Analogy:** A new developer learns more from three real review comments than from "write good comments".

## Use it for
- A consistent output format (location, issue, severity, fix)
- Ambiguous cases, such as choosing between two tools
- Fewer false positives (acceptable pattern vs real problem)
- Extraction from different document shapes (inline citations vs bibliography)

## Example

```xml
<example>
  <code>catch (e) {}  // in payment code</code>
  <finding>{"location":"pay.ts:42","issue":"error swallowed","severity":"high","fix":"log and rethrow"}</finding>
  <why>A lost payment error costs money.</why>
</example>
<example>
  <code>catch (e) {}  // optional cache warm-up</code>
  <finding>none</finding>
  <why>The failure is intentional and harmless.</why>
</example>
```

```text
"a pinch of salt"  -> {"amount":"a pinch","unit":null}
"200g flour"       -> {"amount":200,"unit":"g"}
(no temperature)   -> {"temperature":null}
```

## The common mistakes

| Mistake | Why it's bad | Do this |
|---|---|---|
| Many easy, similar examples | Wastes tokens and the model copies them | Use 2-4 different hard cases |
| Only examples that report a problem | The model flags everything | Add "do not flag" examples |
| No reason in the example | The model can't apply it to new cases | Explain why you chose that answer |
| Expecting a guarantee | Few-shot is still probabilistic | Use hooks, schemas or code checks |

**How it may be asked:** "Detailed instructions still give inconsistent output. What next?" Answer: targeted few-shot examples.

---

# 4.3 Structured output with tool use and JSON schemas

**Idea:** Give the model a tool whose input is your schema. Read the data from the `tool_use` block.

**بالعربي:** ادي الموديل tool الـ input بتاعها هو الـ schema، واقرا الداتا من `tool_use`.

**Analogy:** A form keeps the shape correct, but someone can still write the wrong number in a box.

## Example

```ts
const tools = [{
  name: "extract_invoice",
  description: "Extract data from an invoice",
  strict: true,
  input_schema: {
    type: "object",
    properties: {
      total: { type: "number" },
      po_number: { type: ["string", "null"] },        // may be missing
      category: { type: "string", enum: ["hardware", "software", "unclear", "other"] },
      category_detail: { type: ["string", "null"] },  // used with "other"
    },
    required: ["total", "po_number", "category", "category_detail"],
    additionalProperties: false,
  },
}];
// data = response.content.find(b => b.type === "tool_use").input
```

## tool_choice

| Value | Meaning | Use when |
|---|---|---|
| `{type: "auto"}` | The model may call a tool or answer in text | A tool is needed only sometimes |
| `{type: "any"}` | It must call a tool, and it picks which one | The document type is unknown |
| `{type: "tool", name: "extract_metadata"}` | It must call this tool | This step must run first |

**Easy rule:** sometimes = `auto`. Always, but I don't know which = `any`. Always, and I know which = forced.

## Schema design
- Make a field **nullable** when the document may not contain it.
- Add `unclear` for ambiguous cases, and `other` plus a detail field for new categories.
- Put format rules in the prompt, such as "dates as YYYY-MM-DD".

## Two types of errors

| Type | Examples | Who catches it |
|---|---|---|
| Syntax / schema | Broken JSON, wrong type, missing field, value not in the enum | Tool use with `strict: true` |
| Semantic | Wrong sum, end date before start date, age -5, discount 150, phone in the email field | Your code |

**Note on current docs (checked 2026-12-23):** some newer models, such as Opus 5.5 and Sonnet 5.5, reject `any` and forced tool choice. There you use `auto` with strict tools, or structured outputs. For the exam, know all three values.

## The common mistakes

| Mistake | Why it's bad | Do this |
|---|---|---|
| All fields required and non-null | The model invents missing values | Make uncertain fields nullable |
| Enum without `other` or `unclear` | The model is forced into a wrong category | Add them, plus a detail field |
| Thinking valid JSON means correct data | The meaning can still be wrong | Validate in code |
| Using `auto` when you must get data | The model may answer in text | Use `any` or forced, where the model supports it |
| Forcing one tool for unknown documents | Data is squeezed into the wrong schema | Use `any` |

**How it may be asked:** An unknown document type, a step that must run first, or valid JSON with wrong totals.

---

# 4.4 Validation, retry and feedback loops

**Idea:** Check the output in code. If the model made a mistake, send it the exact error. If the source is wrong or incomplete, flag it.

**بالعربي:** لو الموديل غلط → retry. لو المستند نفسه غلط أو ناقص → flag أو null.

**Analogy:** "Your total in question 3 is wrong" helps a student. "Try again" does not.

## Retry with error feedback
Send all three things:
1. The original document
2. The failed extraction
3. The specific validation errors

Limit the number of retries.

```ts
prompt = `Document: ${doc}
Your previous extraction: ${JSON.stringify(result)}
Errors: ${errors.join("; ")}
Re-check the document and fix these.`;
```

## Will a retry help?

| Problem | Retry? |
|---|---|
| Wrong format, value in wrong field, missed item | Yes |
| The data is only in a file you did not send | No: send the file or return `null` |
| The document contradicts itself (30 days and 60 days) | No: return both and flag |
| The document's own total is wrong | No: flag for a human |

```json
{ "stated_total": 500, "calculated_total": 450, "conflict_detected": true }
```

## detected_pattern (finding false positives)
A tag that names what triggered a finding.

```json
{ "issue": "Unused variable", "detected_pattern": "unused_variable" }
```

The loop:
1. Tag every finding.
2. Save which findings developers dismiss.
3. Compare the dismissal **rate** of each pattern.
4. Read a sample and find the common cause.
5. Fix the prompt and add few-shot examples.
6. Measure the rate again.

## The common mistakes

| Mistake | Why it's bad | Do this |
|---|---|---|
| "It's wrong, try again" | The model does not know what to fix | Send the document, old output and errors |
| Retrying for missing data | The model may invent it | Provide the source or return `null` |
| Retrying until conflicting numbers match | It changes or hides real data | Flag the conflict |
| Thinking a schema catches wrong totals | A schema checks shape, not math | Calculate and compare in code |
| Free-text findings with no tag | You can't group dismissals | Add `detected_pattern` |

**How it may be asked:** When will a retry fail? How do you analyze false positives?

---

# 5.1 Conversation context in long interactions

**Idea:** Context is limited. Keep important facts exact and easy to see, and remove noise.

**بالعربي:** الأرقام المهمة تفضل زي ما هي، والزيادة تتشال.

**Analogy:** A support agent keeps the order number on a sticky note, not inside a pile of papers.

## Problems and fixes

| Problem | What you see | Fix |
|---|---|---|
| Progressive summarization | "$247.50 by Dec 28" becomes "a refund soon" | Case facts block |
| Lost in the middle | Middle reports are ignored | Key findings first, then section headers |
| Tool result bloat | 40 fields returned, 5 needed | Trim the output |
| Stateless API | The model forgets earlier turns | Send the conversation history |
| Verbose subagent output | Long text, no sources | Structured data with dates and sources |

A sliding window keeps only recent messages. Old facts drop out unless you save them. Tool definitions also use context.

## Examples

```ts
// Case facts: in every prompt, outside the summarized history
const system = `${instructions}
<case_facts>${JSON.stringify([{ orderId: "A-1001", refund: 247.5, status: "pending" }])}</case_facts>`;

// Trim before the result enters the history
const trim = (o) => ({ orderId: o.id, status: o.status, total: o.total,
  deliveredAt: o.deliveredAt, returnEligible: o.returnEligible });
```

```json
{ "fact": "Market grew 12%", "source": "report.pdf p.4",
  "date": "2025", "method": "sales data", "relevance": 0.9 }
```

```md
# Key findings
- [R1] Sales up 12% (2025)
- [R2] Churn is 8%, main cause: price

# Details
## Report 1: Sales
## Report 2: Churn
```

Why dates matter: 8% growth in 2023 and 12% in 2025 are not a contradiction.

## The common mistakes

| Mistake | Why it's bad | Do this |
|---|---|---|
| Summarizing exact values | Amounts and dates become vague | Keep them in a case facts block |
| Only using a bigger context window | Noise and position effects stay | Trim and organize the input |
| Keeping full tool results | Tokens are wasted on unused fields | Keep only relevant fields |
| Joining reports with no structure | The middle gets missed | Summary first and headers |
| Subagents returning facts without dates or sources | No citation, false conflicts | Require metadata |

**How it may be asked:** A support bot gives a wrong amount, or a synthesis agent misses findings from middle reports.

---

# 5.4 Context in large codebase exploration

**Idea:** Save findings outside the conversation, and keep noisy searches away from the main agent.

**بالعربي:** احفظ بره المحادثة، وابعت subagents للشغل اللي بيعمل دوشة.

**Analogy:** A detective keeps a notebook, sends assistants to search rooms, and continues tomorrow from the case file.

**Warning sign (context degradation):** The agent says "typically, a service does this" instead of naming the real classes it found.

## Tools

| Tool | Use it when |
|---|---|
| Scratchpad file | Findings must survive a long session |
| Subagent | A search creates a lot of output |
| `/compact` | The context is filling up |
| State manifest | A workflow may crash and resume |

## Examples

```md
<!-- scratchpad.md -->
- Refund flow: RefundController -> RefundService -> PaymentGateway.reverse()
- Tests: tests/refund/*.spec.ts
- Open question: who retries failed refunds?
```

```json
{ "agentId": "trace-refunds", "status": "in_progress",
  "findings": ["RefundService calls PaymentGateway.reverse()"],
  "checkedFiles": ["service.ts"], "remainingFiles": ["retry.ts"] }
```

## Crash recovery
1. Each agent saves its state while it works.
2. The manifest lists the agents, their status and their state files.
3. On resume, the coordinator reads the manifest.
4. It skips finished work and puts saved state into the new prompts.
5. It retries transient failures and escalates permission failures.

Between phases, summarize the last phase and give the summary to the next subagents.

## The common mistakes

| Mistake | Why it's bad | Do this |
|---|---|---|
| Running `/compact` before saving findings | Exact details can be lost | Write the scratchpad first |
| Doing all searches in the main agent | Noise fills the context | Send focused subagents |
| Saving state only at the end | A crash loses everything | Save during the work |
| Saving status without progress | Work is repeated | Save findings, checked and remaining items |
| Marking a task done before its output is saved | The result can be lost and never redone | Save output, then mark done |

**How it may be asked:** An agent forgets early discoveries, or a multi-agent job crashes.

---

# Similar things: what is the difference?

| Pair | Difference |
|---|---|
| Trimming vs `PostToolUse` | Trimming is the goal. The hook is one way to do it |
| Case facts vs Scratchpad | Sent in every prompt vs saved in a file and read when needed |
| Scratchpad vs Manifest | What we learned vs where we stopped |
| Partial results vs Manifest | A message to decide now vs saved progress for later |
| Manifest vs `--resume` | State your code saves vs a saved conversation |
| `/compact` vs New session with summary | Shorter history vs a clean start without stale data |
| Fork vs Subagent | Copy the history to try a path vs a separate context for one job |
| Structured error vs Hook | Reports a failure vs prevents an action |
| Hook vs Few-shot | Guarantees a rule vs improves judgment and format |
| Schema vs Code validation | Checks shape vs checks meaning |
| `any` vs Forced tool | The model picks vs you pick |
| Retry vs Flag | The model's mistake vs the source's problem |

# Keywords that point to the answer

| The question says | Think of |
|---|---|
| "must always", "guarantee", "compliance" | Hook |
| "inconsistent format", "ambiguous cases" | Few-shot |
| "exact amounts are lost" | Case facts block |
| "middle findings are missed" | Summary first and headers |
| "context is filling up" | `/compact`, trimming, subagent |
| "typical patterns" | Scratchpad and subagents |
| "crash", "resume the workflow" | State manifest |
| "files changed since last session" | Name the files, or start fresh |
| "compare approaches" | Fork |
| "unknown document type" | `tool_choice: any` |
| "valid JSON but wrong values" | Code validation |
| "model invents missing values" | Nullable fields |
| "keeps retrying", "Operation failed" | Structured error with `isRetryable` |
| "developers dismiss findings" | `detected_pattern` |
