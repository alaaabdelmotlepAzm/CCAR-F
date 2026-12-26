# Claude Certified Architect: Study Reference
 
**Covers 30 task statements:** 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7, 2.1, 2.2, 2.3, 2.4, 2.5, 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 5.1, 5.2, 5.3, 5.4, 5.5, 5.6
 
> This is not the whole exam. The "How it may be asked" lines and the practice questions are my own, based on the task wording. Check the official exam guide for the real format and content.
 
## How to review with this file
1. Read the **Big picture** table.
2. For each task, read the idea, then cover the **Do this** column of the mistakes table and guess it.
3. Read **Similar things** and **Keywords**.
4. Do the **Practice questions** without looking at the answers.
 
## Big picture
 
| Task | The question it answers | Short answer |
|---|---|---|
| 1.1 Agentic loop | How does an agent run until the task is done? | Follow `stop_reason`, return tool results |
| 1.2 Coordinator pattern | How do I organize several agents? | A coordinator splits, delegates and checks |
| 1.3 Subagents | How do I spawn subagents and give them context? | Put everything in the prompt; spawn in parallel |
| 1.4 Workflows and handoff | How do I force step order and hand over to a human? | Gates in code, structured handoff |
| 1.5 Hooks | How do I enforce a rule or clean tool data? | Run my own code around tool calls |
| 5.2 Escalation | When do I solve, ask, or escalate? | Explicit criteria, not mood or confidence |
| 5.3 Error propagation | How do errors travel between agents? | Structured context and marked gaps |
| 1.6 Task decomposition | How do I split a complex task? | Fixed chain or adaptive plan |
| 1.7 Sessions | How do I continue or branch earlier work? | Resume, fork, or start fresh |
| 2.2 MCP errors | How should a tool report a failure? | Say what failed and if a retry helps |
| 2.1 Tool descriptions | How does the model pick the right tool? | Clear descriptions with boundaries |
| 2.3 Tool distribution | Which tools does each agent get? | Few tools, scoped by role |
| 2.4 MCP servers | How do I plug in external tools and data? | Right scope, secrets as `${VAR}` |
| 2.5 Built-in tools | Which tool searches, reads or changes files? | Grep, Glob, Read, Write, Edit, Bash |
| 3.1 CLAUDE.md | Where do project instructions live? | User, project or directory level |
| 3.2 Commands and skills | How do I save a repeated workflow? | `/name`, team or personal |
| 3.3 Path rules | How do I load rules only when relevant? | `paths` globs in `.claude/rules/` |
| 3.4 Plan mode | Plan first or just do it? | Big or unclear = plan |
| 3.5 Iteration | How do I improve a wrong result? | Examples, tests, interview |
| 3.6 CI/CD | How do I run Claude Code in a pipeline? | `-p`, JSON schema, limits |
| 4.1 Explicit criteria | How do I reduce false positives? | Say exactly what to report and skip |
| 4.2 Few-shot | How do I get consistent output and judgment? | Show 2-4 targeted examples |
| 4.3 Structured output | How do I get output in a fixed shape? | Tool use with a JSON schema |
| 4.4 Validation and retry | How do I fix bad extractions? | Check in code, then retry or flag |
| 4.5 Batch processing | When do I use the cheaper, slower API? | Only when nobody is waiting |
| 4.6 Multi-pass review | How do I catch more errors? | New instance and separate passes |
| 5.1 Conversation context | How do I keep important facts in a long chat? | Keep exact facts visible, remove noise |
| 5.4 Large codebases | How do I survive a long exploration? | Save findings outside the context |
| 5.5 Human review | What do humans check, and when do I trust the model? | Segment accuracy, sampling, calibration |
| 5.6 Provenance | How do I keep sources and uncertainty? | Claim-source mapping with dates |
 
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
| **Project `CLAUDE.md`** | The whole team needs a guideline | "Prefer named exports" |
| **`@import` / `.claude/rules/`** | The instruction file is too big | `testing.md`, `deployment.md` |
| **Permission deny rule** | Something must be forbidden | `git push --force`; reading `.env` |
| **Command hook** | An action must run every time | Format or lint after an edit |
| **Grep** | Search inside files | All callers of `processRefund` |
| **Glob** | Find files by name or path | `**/*.test.tsx` |
| **Edit** | Change one unique piece of text | Fix one line |
| **Read + Write** | `Edit` text is not unique | `return null;` appears 4 times |
| **`.mcp.json`** | The team needs the same MCP server | Shared Jira server |
| **`~/.claude.json`** | A personal or experimental server | Trying a new server |
| **MCP resource** | The agent explores to learn what exists | Database schema; issue list |
| **Command or skill** | A task you run sometimes | `/review`, `/deploy` |
| **`context: fork`** | A skill produces noisy or exploratory output | Codebase analysis; brainstorming |
| **`argument-hint`** | A command needs input | `[ticket-id]` |
| **Path-specific rule** | Conventions apply to matching files only | `**/*.test.tsx`; `terraform/**/*` |
| **Plan mode** | Large change or several valid approaches | Library migration; queue vs webhooks |
| **Direct execution** | Small, clear change | One validation; bug with a stack trace |
| **Explore subagent** | Discovery output is very long | "Where is the old logger used?" |
| **Input/output examples** | A description is read in different ways | Data transformation |
| **Test-driven iteration** | Results can be checked automatically | Share the failing test |
| **Interview pattern** | Unfamiliar area, unknown questions | Caching; payment retries |
| **`claude -p`** | Claude Code runs in CI | Pull request review job |
| **Independent review instance** | Generated code needs review | A new session reviews it |
| **Explicit criteria** | Findings are noisy or vague | Report bugs and security, skip style |
| **Disable a category** | One finding type is mostly wrong | Pause `style`, keep `security` |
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
| **Coordinator-subagent** | A broad task needs several agents | Research on "renewable energy" |
| **Refinement loop** | The first synthesis has gaps | Targeted search, then synthesize again |
| **Prompt chaining** | The steps are known in advance | Per-file review, then integration pass |
| **Dynamic decomposition** | Findings decide the next step | Tests for a legacy codebase |
| **Message Batches API** | The work can wait up to 24 hours | Nightly tests; weekly audit |
| **Synchronous API** | Someone is waiting for the result | Pre-merge check |
| **Stratified sampling** | Measure errors in high-confidence results | Sample from each document type |
| **Field-level confidence** | Route review attention | Only `due_date` goes to a human |
| **Claim-source mapping** | Several sources are combined | URL, excerpt and date per claim |
| **Coverage annotations** | Some sources failed | "Hydro: GAP, database unavailable" |
| **Prerequisite gate** | A step must happen before another | Verify identity before a refund |
| **Parallel decomposition** | One message has several concerns | Late order + double charge + address change |
| **Structured handoff** | A human takes over without the chat | Refund that needs approval |
| **Escalation** | Human requested, policy gap, or no progress | Competitor price match |
| **Ask for identifier** | Several records match | 3 accounts named "Ahmed Ali" |
| **Agentic loop** | The model must decide the next step from results | Debugging a failing test; investigating an order |
| **Safety cap** | Protect against an endless loop (backup only) | High limit, then log and escalate |
| **Rich tool description** | The model confuses similar tools | `get_customer` vs `lookup_order` |
| **Rename or split a tool** | Tools overlap or one does too much | `analyze_document` into 3 tools |
| **Scoped tools** | Each agent has a clear role | Synthesizer without `web_search` |
| **Constrained tool** | A generic tool could be misused | `load_document` instead of `fetch_url` |
| **Limited cross-role tool** | A simple need from another role is frequent | `verify_fact`; `get_order_status` |
 
---
 
# 1.1 Agentic loops
 
**Idea:** Send a request, run the tools the model asks for, return the results, and repeat until the model is done.
 
**بالعربي:** طول ما `stop_reason` هو `tool_use` كمّل، ولما يبقى `end_turn` خلصنا.
 
**Analogy:** A doctor orders a test, reads the result, then decides the next step. The visit does not end after exactly 3 tests.
 
```ts
while (true) {
  const res = await client.messages.create({ model, max_tokens: 4096, tools, messages });
  messages.push({ role: "assistant", content: res.content });
  if (res.stop_reason !== "tool_use") break;   // also handle max_tokens etc.
 
  const results = [];
  for (const b of res.content) {
    if (b.type !== "tool_use") continue;
    results.push({ type: "tool_result", tool_use_id: b.id,
                   content: await runTool(b.name, b.input) });
  }
  messages.push({ role: "user", content: results });
}
```
 
- **Model-driven:** Claude picks the next tool from the context. Good for open tasks.
- **Fixed sequence:** your code picks the steps. Good when steps never change.
 
## The common mistakes
 
| Mistake | Why it's bad | Do this |
|---|---|---|
| Stopping when the text says "done" | Wording changes and can mislead | Check `stop_reason` |
| Stopping because there is text | A reply can have text and a tool call | Check `stop_reason` |
| Using a low iteration cap as the main stop | Unfinished work is cut off | Stop on `end_turn`; keep a high safety cap |
| Removing the cap completely | A failing tool can loop forever | On hitting the cap, log and escalate |
| Not returning tool results | The model can't continue | Append them with the same `tool_use_id` |
 
**How it may be asked:** Which loop design is an anti-pattern? Read for words like **NOT**, **best** and **anti-pattern**.
 
---
 
# 1.2 Coordinator-subagent orchestration
 
**Idea:** One coordinator plans, delegates, collects and checks. Subagents communicate only through it.
 
**بالعربي:** الـ coordinator هو المدير: بيقسّم، ويختار، ويوزّع، ويراجع النواقص.
 
**Analogy:** An editor assigns topics to reporters, reads the drafts and sends someone back for what is missing.
 
```text
              Search agent
                   ↕
User ↔ Coordinator ↔ Analysis agent
                   ↕
              Synthesis agent
```
 
| Job | Meaning |
|---|---|
| Decompose | Split the question and cover the whole topic |
| Select | Call only the agents the query needs |
| Partition | Give each a different subtopic or source type |
| Refine | Find gaps, re-delegate, synthesize again |
 
- Subagents do not inherit the coordinator's history.
- Routing through the coordinator gives observability and consistent error handling.
 
## The common mistakes
 
| Mistake | Why it's bad | Do this |
|---|---|---|
| Always running the full pipeline | Slow and costly | Select agents by query complexity |
| Very narrow decomposition | Parts of the topic are missed | Cover the whole topic first |
| Same task to several agents | Duplicate work | Partition the scope |
| Accepting the first synthesis | Gaps remain | Evaluate and re-delegate |
 
**How it may be asked:** A report misses whole areas although each subagent did its task. The root cause is the coordinator's decomposition.
 
---
 
# 1.3 Subagent spawning and context passing
 
**Idea:** A subagent knows only what you put in its prompt.
 
**بالعربي:** الـ subagent ما يعرفش أي حاجة غير اللي تبعتهاله في الـ prompt.
 
> **Important: Fork vs Subagent.** To compare two approaches from one shared analysis, use a **fork**. A fork **keeps** the history. A subagent starts **without** it.
 
```ts
allowedTools: ["Task", "Read"],          // coordinator needs "Task"
agents: {
  "web-researcher": {
    description: "Finds recent sources on a topic",
    prompt: "You are a research specialist...",
    tools: ["WebSearch", "WebFetch"],
  },
}
```
 
- The exam says `Task`. Newer versions call this tool `Agent`.
- Pass **complete findings**, with source URLs, document names and page numbers.
- **Parallel:** the coordinator sends several `Task` calls in **one response**.
- Give goals and quality criteria, not step-by-step instructions.
 
## The common mistakes
 
| Mistake | Why it's bad | Do this |
|---|---|---|
| Assuming the subagent saw the chat | It invents or misses facts | Put full findings in the prompt |
| Forgetting `"Task"` in `allowedTools` | Spawning does not work as intended | Add it |
| One `Task` call per turn | Independent jobs wait for each other | Several calls in one response |
| Very detailed step lists | The subagent can't adapt | State goals and quality criteria |
| Plain text findings | Sources get lost | Structured content plus metadata |
 
**How it may be asked:** A synthesis report has no citations, or research runs too slowly.
 
---
 
# 1.4 Multi-step workflows, enforcement and handoff
 
**Idea:** If a step must happen first, enforce it in code. When a human takes over, give them everything they need.
 
**بالعربي:** الخطوة الإجبارية تتفرض بالكود، والتسليم للإنسان يكون كامل ومنظم.
 
**Analogy:** An ATM does not ask you to enter the PIN first. It will not give money without it.
 
```ts
// PostToolUse on get_customer
if (result.verified) verifiedId = result.customerId;
 
// PreToolUse on process_refund: the gate
if (!verifiedId || input.customerId !== verifiedId)
  return deny("Verify the customer with get_customer first.");
```
 
**Several concerns:** split them, investigate in parallel with shared context, then give one answer.
 
```json
{ "customerId": "C-1042", "rootCause": "Wrong product code shipped",
  "refundAmount": 180, "recommendedAction": "Approve refund, arrange pickup",
  "alreadyDone": ["identity verified", "order confirmed"] }
```
 
## The common mistakes
 
| Mistake | Why it's bad | Do this |
|---|---|---|
| Ordering rules only in the prompt | Non-zero failure rate | Use a prerequisite gate |
| Handling only the first concern | The customer must ask again | Split into all items |
| Investigating one by one from zero | Slow and repeats work | Parallel, with shared context |
| "Customer needs help" as a handoff | The human starts from zero | ID, root cause, amount, action |
 
**How it may be asked:** An agent sometimes refunds without verifying identity. What is the best fix?
 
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
 
# 1.6 Task decomposition strategies
 
**Idea:** If you know the steps, chain them. If findings decide the next step, adapt.
 
**بالعربي:** لو عارف الخطوات من الأول: chaining. لو كل اكتشاف ممكن يغيّر الخطة: dynamic.
 
**Analogy:** A recipe has fixed steps. A detective's next move depends on the last clue.
 
| Prompt chaining | Dynamic decomposition |
|---|---|
| Fixed steps | Subtasks created from findings |
| Predictable work (PR review) | Open investigation |
 
```text
Review:  each file alone -> one cross-file integration pass
Legacy tests: map -> prioritize -> test -> discover dependency -> change plan
```
 
## The common mistakes
 
| Mistake | Why it's bad | Do this |
|---|---|---|
| Reviewing many files in one pass | Attention dilution | Per-file passes plus integration pass |
| Only per-file passes | Cross-file bugs are missed | Add the integration pass |
| Fixed pipeline for an unknown problem | Can't follow new findings | Adapt the plan |
| Using a bigger context window | Attention problem remains | Split the task |
 
**How it may be asked:** A 20-file review is inconsistent, or "add tests to a legacy codebase".
 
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
 
# 2.1 Tool interfaces: descriptions and boundaries
 
**Idea:** The model picks a tool mainly by reading its description.
 
**بالعربي:** الـ description هو اللي الموديل بيختار بيه. لو ضعيف أو متشابه هيغلط.
 
**Analogy:** Two doors both labeled "Office" make you guess. "Billing" and "Support" do not.
 
```ts
{ name: "extract_web_results",
  description: `Extracts titles and snippets from web search results.
Input: raw results from web_search.
Example: "list the sources found about market growth".
Do NOT use for uploaded files; use extract_data_points.` }
```
 
A good description has: purpose, input format, output, example query, edge cases, and when not to use it.
 
| Problem | Fix |
|---|---|
| Short descriptions | Add detail and boundaries |
| Two tools overlap | Rename and rewrite |
| One tool does too much | Split it (`extract_data_points`, `summarize_content`, `verify_claim_against_source`) |
| Too many tools | Distribute by role (Task 2.3) |
 
## The common mistakes
 
| Mistake | Why it's bad | Do this |
|---|---|---|
| One-line descriptions | The model guesses | Add inputs, examples, boundaries |
| Near-identical tools | Misrouting | Rename and differentiate |
| One "do everything" tool | Unclear input and output | Split by purpose |
| Keyword rules in the system prompt | They can override descriptions | Review the wording |
| Adding few-shot or a router first | The root cause stays | Fix the descriptions first |
 
**How it may be asked:** The agent calls `get_customer` instead of `lookup_order`. What is the first fix?
 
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
 
# 2.3 Tool distribution and tool choice
 
**Idea:** Give each agent only the tools its job needs.
 
**بالعربي:** أدوات قليلة حسب الدور. الحاجة البسيطة المتكررة ليها tool محدودة، والمعقدة ترجع للـ coordinator.
 
**Analogy:** A chef with 5 knives picks the right one faster than a chef with 18.
 
```ts
const agents = {
  researcher:  { tools: ["web_search", "load_document"] },
  synthesizer: { tools: ["verify_fact", "write_report"] }, // no web_search
};
 
// Turn 1: this tool must run first
tool_choice: { type: "tool", name: "extract_metadata" }
// Turn 2 and later
tool_choice: { type: "auto" }
```
 
- About 4-5 focused tools is better than 18. More tools make selection less reliable.
- Replace a generic `fetch_url` with `load_document`, which checks the URL.
- Simple frequent checks use `verify_fact`. Complex cases go through the coordinator.
- `any` means the model must call a tool and cannot reply with plain text.
 
## The common mistakes
 
| Mistake | Why it's bad | Do this |
|---|---|---|
| Giving every agent all tools | Wrong tool selection | Scope tools by role |
| Giving the synthesizer `web_search` | It starts doing research | Give `verify_fact` only |
| Using a generic tool | It can be used for unintended things | Use a narrow, validated tool |
| Sending every small check to the coordinator | Slow round trips | Add a limited cross-role tool |
| Forcing the same tool every turn | The agent can't move on | Force once, then `auto` |
 
**How it may be asked:** A synthesis agent searches the web when it should not, or a coordinator is slowed by many small fact checks.
 
---
 
# 2.4 Integrating MCP servers
 
**Idea:** MCP plugs external tools and data into the agent. Choose who gets it, and keep secrets out of git.
 
**بالعربي:** `.mcp.json` للفريق، `~/.claude.json` ليك إنت، والـ token يتكتب كمتغير.
 
**Analogy:** A USB port: one standard way to plug in GitHub, Jira or a database.
 
```json
{ "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": { "Authorization": "Bearer ${GITHUB_TOKEN}" }
    } } }
```
 
| Tool | Resource |
|---|---|
| An action (`create_issue`) | Content to read (issue list, schema) |
 
- Tools from all configured servers are available at the same time.
- A resource shows what data exists, so there are fewer exploratory calls.
- Use an existing server for standard tools (Jira). Build a custom one for team workflows.
 
## The common mistakes
 
| Mistake | Why it's bad | Do this |
|---|---|---|
| Real token in `.mcp.json` | The secret leaks into git | Use `${VAR}` |
| Team server in `~/.claude.json` | Teammates don't get it | Use `.mcp.json` |
| Short MCP tool descriptions | The agent prefers built-in tools such as `Grep` | Describe abilities and outputs |
| Many calls to discover data | Wasted time and context | Expose a resource |
| Custom server for Jira | Extra maintenance | Use an existing server |
 
**How it may be asked:** A teammate is missing tools, or the agent ignores a better MCP tool.
 
---
 
# 2.5 Built-in tools
 
**Idea:** Pick the tool by what you are looking for or changing.
 
**بالعربي:** Grep جوه الملفات، Glob على الأسامي، ولو Edit فشل: Read وبعدين Write.
 
**Analogy:** In a library, Glob searches titles, Grep searches inside books, Read opens one.
 
| Tool | Use it to |
|---|---|
| Grep | Search file contents |
| Glob | Find files by name or path pattern |
| Read | Load a whole file |
| Write | Create or replace a whole file |
| Edit | Change one unique piece of text |
| Bash | Run commands |
 
- Explore step by step: Grep for entry points, Read, follow imports.
- Wrapper modules: list all exported names, then Grep each one.
- `Edit` not unique: add surrounding lines, or Read + Write (the exam's fallback).
 
## The common mistakes
 
| Mistake | Why it's bad | Do this |
|---|---|---|
| Glob to find a function call | It only matches file names | Use Grep |
| Reading every file first | Fills the context | Grep, then Read |
| Repeating a non-unique Edit | It fails again | Read + Write |
| Write without Read | Code can be lost | Read first |
| Searching one name only | Aliases are missed | Search all exported names |
 
**How it may be asked:** Find all test files, find callers of a function, or recover from a failed Edit.
 
---
 
# 3.1 CLAUDE.md hierarchy, scoping and organization
 
**Idea:** Where you put an instruction decides who gets it.
 
**بالعربي:** ملف المستخدم ليك إنت بس، وملف المشروع للفريق كله.
 
**Analogy:** A personal notebook, a team handbook, and a sign on one room's door.
 
| Level | File | Who gets it |
|---|---|---|
| User | `~/.claude/CLAUDE.md` | Only you, not in git |
| Project | `CLAUDE.md` or `.claude/CLAUDE.md` | The team, through git |
| Directory | `packages/api/CLAUDE.md` | Work in that folder |
 
```md
# packages/api/CLAUDE.md
@../../docs/api-standards.md
```
 
- Split a large file into `.claude/rules/testing.md`, `api-conventions.md`, `deployment.md`.
- Run `/memory` to see which files are loaded.
 
| Requirement | Use |
|---|---|
| Preference | `CLAUDE.md` (guidance) |
| Prohibition | Permission deny rule (enforced) |
| Must run every time | Hook (enforced) |
 
```json
{ "permissions": { "deny": ["Read(./.env)"] },
  "hooks": { "PostToolUse": [{ "matcher": "Edit|Write",
    "hooks": [{ "type": "command", "command": "npm run format" }] }] } }
```
 
## The common mistakes
 
| Mistake | Why it's bad | Do this |
|---|---|---|
| Team rules in the user file | Teammates don't get them | Move them to the project file and commit |
| One huge `CLAUDE.md` | Hard to maintain, wastes context | `@import` or `.claude/rules/` |
| Critical rules only in `CLAUDE.md` | They can be ignored | Permission rule or hook |
| Guessing why behavior differs | Wrong diagnosis | Check with `/memory` |
 
**How it may be asked:** A new team member does not receive the instructions. Why, and what do you change?
 
---
 
# 3.2 Custom slash commands and skills
 
**Idea:** Save a repeated workflow once, then run it with `/name`.
 
**بالعربي:** الـ CLAUDE.md شغال دايماً، والـ skill بتناديه لما تحتاجه.
 
| Scope | Command | Skill |
|---|---|---|
| Team (in git) | `.claude/commands/` | `.claude/skills/<name>/SKILL.md` |
| Only you | `~/.claude/commands/` | `~/.claude/skills/` |
 
```md
---
description: Write tests for a file
argument-hint: "[file-path]"
context: fork
allowed-tools: Read, Grep, Write
---
Write unit tests for $ARGUMENTS. Report only a short summary.
```
 
- `context: fork` runs the skill in an isolated subagent **without** your chat history. It is not `fork_session`.
- `argument-hint` shows what to type. `$ARGUMENTS` receives what you typed.
- For a personal version of a team skill, use a **different name**.
- **Exam:** `allowed-tools` restricts tools. **Current docs:** it pre-approves them; use `disallowed-tools` or a deny rule to remove tools. Commands are now merged into skills.
 
## The common mistakes
 
| Mistake | Why it's bad | Do this |
|---|---|---|
| Team command in `~/.claude/` | Teammates don't get it | Put it in `.claude/` and commit |
| Verbose analysis in the main chat | Fills the context | Use `context: fork` |
| Forking a task that needs the chat | The fork can't see it | Run it in the main conversation |
| Workflows inside `CLAUDE.md` | Loaded every time | Make a skill |
 
**How it may be asked:** Where to put a team command, or which option keeps skill output out of the main conversation.
 
---
 
# 3.3 Path-specific rules
 
**Idea:** A rule loads only when you work on matching files.
 
**بالعربي:** الـ `paths` بتحدد إمتى القاعدة تشتغل، ومن غيرها بتشتغل دايماً.
 
```md
<!-- .claude/rules/testing.md -->
---
paths: ["**/*.test.ts", "**/*.test.tsx"]
---
- Mock external APIs.
```
 
| Situation | Use |
|---|---|
| One folder | Directory `CLAUDE.md` |
| A file type spread across folders | `.claude/rules/` with `paths` |
| Everything | Project `CLAUDE.md` |
| A task run sometimes | Skill |
 
- `**/*.py` means any Python file in any folder. `terraform/**/*` means everything in that folder.
- One file can match **several** rules. Check all of them.
 
## The common mistakes
 
| Mistake | Why it's bad | Do this |
|---|---|---|
| All conventions in one `CLAUDE.md` | Irrelevant context and tokens | Path-scoped rules |
| Copying test rules to every folder | Hard to keep in sync | One glob rule |
| Forgetting `paths` | The rule always loads | Add the frontmatter |
| Stopping at the first matching rule | Other rules also apply | Check every pattern |
 
**How it may be asked:** Test files are spread across the codebase. Where do their conventions go?
 
---
 
# 3.4 Plan mode vs direct execution
 
**Idea:** Big or unclear change: plan first. Small and clear change: just do it.
 
**بالعربي:** تغيير كبير أو فيه أكتر من طريقة: plan. صغير وواضح: نفّذ على طول.
 
| Plan mode | Direct execution |
|---|---|
| Many files, library migration | One file |
| Several valid approaches | The fix is obvious |
| Architecture decision | Bug with a clear stack trace |
 
- Plan mode explores and designs **without editing your code**.
- Combine them: plan, approve, then execute.
- The **Explore** subagent searches in its own context and returns a summary.
 
## The common mistakes
 
| Mistake | Why it's bad | Do this |
|---|---|---|
| Coding a large change directly | Expensive rework | Plan first |
| Planning a one-line fix | Wasted time | Execute directly |
| Choosing by urgency | Urgency is not complexity | Look at scope and approaches |
| Exploring everything in the main chat | Context fills up | Use the Explore subagent |
 
**How it may be asked:** A monolith must become microservices, or a single null bug has a stack trace.
 
---
 
# 3.5 Iterative refinement
 
**Idea:** Give something concrete, not just "try again".
 
**بالعربي:** ادي أمثلة أو test فاشل أو اطلب منه يسألك الأول.
 
| Situation | Use |
|---|---|
| I know what I want, but it is misread | 2-3 input/output examples |
| I can check the result automatically | Write tests first, share failures |
| I don't know what I'm missing | Interview pattern |
| Issues affect each other | One detailed message with all of them |
| Issues are independent | Fix them one by one |
 
```text
Input:    { id: 7, phone: null }
Expected: { id: 7, phone: null }
Got:      TypeError: cannot read 'trim' of null
```
 
## The common mistakes
 
| Mistake | Why it's bad | Do this |
|---|---|---|
| More prose after inconsistent results | Still open to interpretation | Give examples |
| "It doesn't work" | Nothing to act on | Send input, expected and actual |
| Coding first in an unknown domain | Design problems are missed | Interview first |
| Fixing linked issues one by one | One fix breaks another | Send them together |
 
**How it may be asked:** A transformation is read differently each time, or a migration fails on null values.
 
---
 
# 3.6 Claude Code in CI/CD
 
**Idea:** In a pipeline, nobody can answer prompts. Run without interaction, get structured output, and set limits.
 
**بالعربي:** في الـ pipeline استخدم `-p` عشان ما يستناش input، وJSON schema، وحدود للـ turns والفلوس.
 
```bash
claude -p "Review this PR diff for bugs and security issues" \
  --output-format json \
  --json-schema "$(cat findings.schema.json)" \
  --max-turns 10 \
  --max-budget-usd 2
```
 
| Need | Use |
|---|---|
| No hanging on input | `-p` / `--print` |
| Machine-readable findings | `--output-format json` + `--json-schema` |
| Stop endless or expensive runs | `--max-turns`, `--max-budget-usd` |
| Project standards and fixtures | `CLAUDE.md` |
| Instructions for code review only | `REVIEW.md` |
| Add to the default system prompt | `--append-system-prompt` |
| Replace the default system prompt | `--system-prompt` |
 
- Review with an **independent session**. The session that wrote the code is weaker at finding its own mistakes.
- Re-review after new commits: pass the earlier findings and ask for **new or unresolved** issues only.
- Test generation: pass the **existing tests** to avoid duplicates.
 
## The common mistakes
 
| Mistake | Why it's bad | Do this |
|---|---|---|
| No `-p` in CI | The job hangs waiting for input | Add `-p` |
| Parsing free text | It breaks easily | Use JSON with a schema |
| The writer session reviews itself | It keeps the same assumptions | Start a new instance |
| Re-review with no earlier findings | Duplicate PR comments | Include them |
| No limits | Time and cost can grow | Set turn and budget limits |
 
**How it may be asked:** A pipeline hangs, comments are duplicated, or generated tests repeat existing ones.
 
---
 
# 4.1 Explicit criteria to reduce false positives
 
**Idea:** Do not say "be careful". Say exactly what to report and what to skip.
 
**بالعربي:** حدد إيه اللي يتبلغ وإيه اللي يتساب. لو category مزعجة، اقفلها هي بس لحد ما تصلحها.
 
**Analogy:** "Stop suspicious people" is vague. "Stop anyone without a badge" is precise.
 
| Vague | Explicit |
|---|---|
| "Check that comments are accurate" | "Flag a comment only when it contradicts the code" |
| "Be conservative" | "Report bugs and security issues; skip minor style" |
 
```text
critical: SQL built from user input
medium:   external call with no error handling
low:      misleading variable name
(give a code example for each level)
```
 
- A **category** is a type of finding (security, bugs, style, comments). `detected_pattern` is the exact trigger inside it.
- One noisy category destroys trust in the accurate ones. Disable **only that category**, fix its prompt, test, and enable it again.
- Disabling is temporary first aid. Better criteria and examples are the real fix.
- Read the number carefully: "80% wrong" is bad, "95% correct" is good.
 
## The common mistakes
 
| Mistake | Why it's bad | Do this |
|---|---|---|
| "Be conservative" or "high confidence only" | No clear rule to follow | List categories to report and skip |
| Severity names with no examples | Labels change between runs | Add a code example per level |
| Stopping the whole agent | Accurate findings are lost too | Disable only the noisy category |
| Keeping a noisy category on | Developers ignore everything | Pause it while you fix it |
 
**How it may be asked:** Developers ignore all findings because one category is often wrong. What do you do first?
 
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
 
# 4.5 Batch processing
 
**Idea:** Cheaper but slower. Use it only when nobody is waiting.
 
**بالعربي:** لو حد مستني النتيجة: synchronous. لو ممكن تستنى لبكرة: batch.
 
**Analogy:** A laundry: you hand in many pieces, each with a tag, and collect them later.
 
| Message Batches API | Synchronous API |
|---|---|
| 50% cheaper | Full price |
| Up to 24h, no latency guarantee | Immediate |
| Nightly reports, weekly audits | Pre-merge checks |
 
- `custom_id` matches each result to its request.
- No multi-turn tool calling inside a batch request.
- Resubmit only the failed IDs, after fixing the cause (chunk long documents).
- Test the prompt on a small sample first.
 
```text
Maximum gap between submissions = SLA - 24h
SLA 30h -> at most 6h; every 4h leaves 2h spare
```
 
## The common mistakes
 
| Mistake | Why it's bad | Do this |
|---|---|---|
| Batch for a blocking check | Developers may wait 24h | Synchronous API |
| Counting on a fast batch | There is no guarantee | Plan for 24h |
| Resubmitting everything | You pay twice | Only the failed `custom_id`s |
| Large batch with an untested prompt | Many bad results | Refine on a sample |
 
**How it may be asked:** Pick the API for a workflow, or a submission schedule for an SLA.
 
---
 
# 4.6 Multi-instance and multi-pass review
 
**Idea:** The writer should not be the only reviewer, and big reviews are split.
 
**بالعربي:** نسخة جديدة تراجع، ولفة لكل ملف وبعدها لفة للربط بين الملفات.
 
**Analogy:** You miss your own typo, but a colleague sees it at once.
 
```text
Pass 1: each file alone       -> local bugs
Pass 2: cross-file            -> data flow (dollars sent, cents expected)
```
 
- An independent instance has no generation reasoning. It beats "review carefully" or extended thinking.
- A verification pass can report confidence per finding, to route some to humans.
- Calibrate confidence against known results. It is not proof.
 
## The common mistakes
 
| Mistake | Why it's bad | Do this |
|---|---|---|
| Same session reviews its code | It keeps the same assumptions | New instance |
| One pass over many files | Attention dilution | Per-file passes plus integration pass |
| Only per-file passes | Cross-file bugs are missed | Add the cross-file pass |
| Trusting raw confidence | It can be confidently wrong | Calibrate it first |
 
**How it may be asked:** A self-review finds nothing, or a large review is inconsistent.
 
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
 
# 5.2 Escalation and ambiguity
 
**Idea:** Use clear rules for when to solve, ask, or hand over.
 
**بالعربي:** طلب إنسان → حوّله فوراً. متضايق بس → حل المشكلة. السياسة ساكتة → escalate.
 
| Situation | Action |
|---|---|
| Customer asks for a human | Escalate immediately, without investigating first |
| Frustrated, but the issue is simple | Acknowledge and solve; escalate if they ask for a human |
| Policy is silent, unclear, or needs an exception | Escalate |
| No progress is possible | Escalate |
| Several customers match | Ask for another identifier |
 
```text
Customer: "This is ridiculous, my order is late!"
Agent: "I'm sorry. I can check it right now."   (solvable, no human requested)
 
Customer: "I want a real person."
Agent: escalate_to_human                          (explicit request)
```
 
## The common mistakes
 
| Mistake | Why it's bad | Do this |
|---|---|---|
| Investigating after a request for a human | Ignores the customer's choice | Escalate immediately |
| Escalating every angry customer | Humans get easy cases | Offer a solution first |
| Using sentiment or confidence scores | They don't show real complexity | Explicit criteria and few-shot examples |
| Guessing between matching records | Wrong account | Ask for an identifier |
 
**How it may be asked:** A customer asks for a competitor price match, and the policy only covers your own site.
 
---
 
# 5.3 Error propagation across agents
 
**Idea:** Give the coordinator enough detail to decide, and say in the report what is missing.
 
**بالعربي:** الـ subagent يقول إيه اللي فشل وجرّب إيه، والتقرير يوضح النواقص.
 
**Analogy:** "No story" helps nobody. "The archive was down, I got 2 of 3 sources, try the library" lets the editor decide.
 
```json
{ "failureType": "timeout",
  "attempted": "journal search 'solar costs 2025', 3 tries",
  "partialResults": [{ "claim": "Panel prices fell", "source": "report-a" }],
  "alternatives": ["try industry reports", "narrow the date range"] }
```
 
```md
## Solar - well supported (4 sources)
## Hydro - GAP: journal database unavailable
```
 
- Task 2.2 is how a **tool** reports an error. Task 5.3 is how errors **travel between agents**.
- "Searched and found nothing" is a success. "Could not search" is a failure.
 
## The common mistakes
 
| Mistake | Why it's bad | Do this |
|---|---|---|
| "Search unavailable" | No basis for a decision | Type, attempt, partial results, alternatives |
| Returning `[]` for a failure | Silent wrong answer | Report it as a failure |
| Stopping everything on one failure | Good work is lost | Continue with partial results |
| Retrying a valid empty result | Wasted calls | Accept it as an answer |
| Report with no gap notes | False confidence | Add coverage annotations |
 
**How it may be asked:** One subagent times out. What should it return, and what should the final report show?
 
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
 
# 5.5 Human review and confidence calibration
 
**Idea:** You cannot review everything, so measure where errors are and send people there.
 
**بالعربي:** المتوسط ممكن يخدع. قيس لكل نوع، وخد عينة حتى من اللي الموديل متأكد منه.
 
**Analogy:** A class average of 90% can hide one subject that everyone fails.
 
```json
{ "total":  { "value": 500, "confidence": 0.97 },
  "vendor": { "value": "ACME", "confidence": 0.45 } }
```
 
- Check accuracy by **document type** and **field** before automating.
- Take a **stratified random sample** of high-confidence extractions.
- Set thresholds with a **labeled validation set** (documents with known answers).
- Send low-confidence, ambiguous or contradictory cases to humans.
 
## The common mistakes
 
| Mistake | Why it's bad | Do this |
|---|---|---|
| Trusting 97% overall | It can hide a weak segment | Measure each type and field |
| Reviewing only low confidence | Confident errors are missed | Sample the high-confidence ones too |
| Using raw confidence | The number may not be true | Calibrate on labeled data |
 
**How it may be asked:** A manager wants to stop review because overall accuracy is high.
 
---
 
# 5.6 Provenance and uncertainty in synthesis
 
**Idea:** Never lose who said what, and when.
 
**بالعربي:** كل معلومة معاها مصدرها وتاريخها، ولو فيه تعارض اعرض الاتنين.
 
**Analogy:** A research paper: every number has its reference.
 
```json
{ "claim": "Market grew 8%", "source": "url", "excerpt": "...", "date": "2023" }
```
 
| Situation | Do this |
|---|---|
| Two credible sources conflict | Show both with sources |
| Numbers from different years | Treat as change over time, not a conflict |
| Report structure | Separate established and contested findings |
| Content types | Tables for money, prose for news, lists for technical findings |
 
## The common mistakes
 
| Mistake | Why it's bad | Do this |
|---|---|---|
| Summarizing without sources | Claims can't be verified | Keep claim-source mappings |
| Picking one of two values | An unsupported choice | Annotate the conflict |
| Missing dates | Old and new look contradictory | Require dates |
| One format for everything | Harder to read | Match format to content |
 
**How it may be asked:** A report has no citations, or two sources give different statistics.
 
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
| Gate vs Prompt | Guarantees step order vs only guides it |
| Frustration vs Request for a human | Solve first vs escalate now |
 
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
| "before", "must verify first" | Prerequisite gate |
| "human can't see the conversation" | Structured handoff |
| "asks for a human", "policy does not mention" | Escalate |
| "multiple matches" | Ask for another identifier |
| "loop stops early", "when to terminate" | `stop_reason`, not text or a low cap |
| "too many tools", "wrong tool selected" | Scope tools by role |
| "similar tools", "minimal descriptions" | Improve descriptions first |
| "false positives", "developers lose trust" | Explicit criteria; disable the noisy category |
| "new team member", "not following the rules" | User-level vs project-level `CLAUDE.md` |
| "never", "every time" in Claude Code | Permission deny rule, hook |
| "verbose skill output" | `context: fork` |
| "files spread across the codebase" | Path rule with a glob |
| "architectural", "many files" | Plan mode |
| "interpreted differently each time" | Input/output examples |
| "pipeline hangs" | `-p` |
| "duplicate PR comments" | Pass earlier findings |
| "report misses areas" | Coordinator's decomposition |
| "agents repeat each other" | Partition the scope |
| "many files, inconsistent review" | Per-file passes plus integration pass |
| "open-ended", "unknown cause" | Dynamic decomposition |
| "source unavailable", "partial results" | Structured error plus coverage annotations |
| "shared tools", "credentials" | `.mcp.json` with `${VAR}` |
| "many exploratory calls" | MCP resource |
| "find callers", "find by name" | Grep, Glob |
| "text is not unique" | Read + Write |
| "overnight", "cost savings" | Batch API |
| "developers wait", "blocking" | Synchronous API |
| "review its own code" | Independent instance |
| "97% overall", "reduce human review" | Accuracy by segment, stratified sampling |
| "citations lost", "conflicting statistics" | Claim-source mapping; show both |
| "frequent simple checks", "extra round trips" | Narrow cross-role tool |
 
# My weak spots (read these first before the exam)
- Name the root cause, not only the fix.
- Lost in the middle: fix it with order and headers. A scratchpad alone is not enough.
- Fork copies the history. It does not help a forgetful session.
- State files need progress, not only findings.
- `tool_choice`: sometimes = `auto`, unknown type = `any`, known tool = forced.
- A schema checks shape and type. Code checks meaning (age -5 and discount 150 are semantic).
- Retry does not fix conflicting or wrong source data. Flag it.
- A retry needs the failed output too, not only the document and the error.
- An explicit request for a human means escalate now, even if the issue is easy.
- Check what the question asks: an "anti-pattern" question wants the **bad** option.
- `context: fork` has no history; `fork_session` copies it.
- Exact paths: `~/.claude/commands/name.md` is personal; without `~` it is the team folder.
 
# Practice questions
 
**Q1 (1.5).** A bot must never refund over $500.
A) Stronger prompt B) Few-shot C) `PreToolUse` hook D) `PostToolUse` hook
 
**Q2 (1.7).** Most of a service was refactored since yesterday's analysis.
A) Resume B) Fork C) New session with a structured summary D) `/compact`
 
**Q3 (2.2).** A database times out and the tool returns `[]`. What is the best fix?
A) Retry every empty result B) Return `isError: true` with a transient, retryable category C) Tell the model to doubt empty lists D) Stop the workflow
 
**Q4 (4.2).** The review format changes between runs despite detailed instructions.
A) 2-4 few-shot examples B) Larger model C) Longer instructions D) A hook on every response
 
**Q5 (4.3).** Every upload must become structured data, and the document type is unknown.
A) `auto` B) `any` C) Force `extract_invoice` D) Ask for JSON in text
 
**Q6 (4.4).** An invoice's items really do not add up to its printed total.
A) Retry until they match B) Change the total C) Flag it with both values D) Stricter schema
 
**Q7 (5.1).** A synthesis agent ignores the middle reports.
A) `/compact` B) Key findings first and headers C) Manifest D) Fork
 
**Q8 (5.4).** An agent says "typical patterns" after two hours.
A) Scratchpad and subagents B) Few-shot C) `PreToolUse` hook D) Fork
 
## Answers
 
| Q | Answer | Why |
|---|---|---|
| 1 | C | Only code before the call guarantees the block |
| 2 | C | The old tool results are stale |
| 3 | B | A failure must not look like "no results" |
| 4 | A | Examples fix consistency better than more instructions |
| 5 | B | A tool is required and the model must choose it |
| 6 | C | The source is wrong, so a retry can't fix it |
| 7 | B | This is the lost in the middle effect |
| 8 | A | Findings are saved and noise is isolated |
 
