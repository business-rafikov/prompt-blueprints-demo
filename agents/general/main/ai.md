# AI

All rules for AI models used **by the product**, for example chat, search by meaning, extraction or agents. They do not concern the AI agents that develop the product.

**MUST:** follow the OWASP Top 10 for LLM applications (`main/standards`, *Security checklists*), the OWASP cheat sheets on [prompt injection](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html) and, if used, on [MCP](https://cheatsheetseries.owasp.org/cheatsheets/MCP_Security_Cheat_Sheet.html), and the documentation of the provider for the exact model.

| Section | Content |
|---|---|
| *Principles*, *One term for AI* | When AI is used, what always applies, how it is called |
| *Providers and models* | Choice, versions, keys |
| *Format of the output* | JSON, Markdown, text and all other options; checking of answers |
| *Prompts and format of the input* | Structure, roles, examples, history |
| *Agents and tools*, *Retrieval* | Several steps, own documents |
| *Database queries by the model* | SQL tools and their protection |
| *Security* | Foreign instructions, rights, data, abuse |
| *Costs and limits* | Budget, repetitions, switching off |
| *Evaluation*, *Tests* | Quality, attacks |

## Principles

1. **AI only where ordinary code cannot do the task reliably.** Arithmetic, dates, sorting, rights and exact lookups are done by code.
2. **A format proves nothing about the content.** Valid JSON can contain wrong or invented values. Code checks both.
3. **Everything that comes from a model is untrusted,** like the input of an unknown user. Everything that goes into a model can change its behaviour.

## One term for AI

**MUST:** the whole product uses **one** term for the AI that speaks or acts for the user: **"agent"** (preferred) or "assistant". The choice is in the project file.

- It applies everywhere: interface, help, messages, API, names in code and database, logs, prompts and documents. No mixture with "bot", "copilot", "AI helper" or the name of a model.
- Each language of the interface has one fixed translation in the glossary (`main/i18n-l10n`, *Localization*).
- **Foreign terms stay at the border.** Many providers and libraries call the role of the answers `assistant`. Only the connector (*Providers and models*) knows this word: it translates `agent` ↔ `assistant` in both directions. Types, functions and events of a library are wrapped in own ones with our term. Values that the foreign interface requires are not changed on the way out.
- Data is stored with our term, so that a change of provider changes nothing.
- Different things keep different names: the *model* is the technical part that creates the text. A person in customer service is not called "agent" in a product with AI, but for example "support employee".
- An automatic check searches for the other term outside the connector (`dev/automatic-checks`).

## Providers and models

- The product talks to one connector of its own. Provider, model, address, key and prices are configuration; changing them needs no change of the business code.
- Fix the exact model version. A change of model or version is a change of behaviour: repeat *Evaluation* first.
- Check names, prices, limits and parameters in the provider's current documentation, never from memory.
- Before data goes to a provider, clarify with the user: which data, where it is processed, how long it is stored, whether it is used for training (`security/privacy`).
- Keys exist only on the server, never in the browser or a mobile app.
- Licence of local models: `business/legal`, *Licenses*.

## Format of the output

First question: **who reads the result?**

| Reader | Format |
|---|---|
| A program | JSON with a schema enforced by the provider (*structured output*) |
| A program, to start an action | Tool call with a schema |
| A person, short answer | Simple text |
| A person, longer answer with structure | Markdown, limited to named elements |
| Both | JSON with a text field, or text with a few simple marks |

### All options compared

| Format | Suitable for | Weak points | Decision |
|---|---|---|---|
| **JSON with enforced schema** | Extraction, classification, everything processed by code | Not supported by every model; providers permit only a part of JSON Schema; a cut-off answer is useless | **First choice for programs** |
| **JSON only requested in the prompt** | Models without enforcement | Explanations around it, code fences, missing brackets | Only if enforcement is missing, with checking and at most one repetition |
| **JSON Lines** | Many equal records, results during creation | No common frame: number and end must be checked | For long lists; every line is checked separately |
| **Tool call** | Actions, queries, choosing between functions | Arguments can be wrong or caused by foreign text | For actions; rights are checked by code |
| **Simple text** | Chat, messages, speech, SMS | "Simple" is understood differently: name what is forbidden | First choice for short texts |
| **Markdown** | Longer answers, reports, documentation | Many dialects; links and images can carry data out | For people, with a safe display (below) |
| **Text with simple marks**, for example `[S1]` for sources | Answers for people with few machine-readable parts; small and local models; reading during creation | Marks can be missing or invented | Permitted with a described syntax and a strict check |
| **XML or tags** | Separating parts in the **input**; several long texts in one answer | Not necessarily valid XML; foreign text can contain the same tags | Good for input; for output only with simple, fixed tags |
| **YAML** | Configuration read by people | Indentation, and values that change their type (`no`, `1.10`) | Not for output read by programs |
| **CSV, tables** | Compact input of many equal rows | Separators and line breaks in values; columns get mixed up | Input: yes. Output: JSON, from which code creates the CSV |
| **HTML** | – | Scripts and foreign content | **NEVER** display it directly. Let the model deliver data or Markdown, and code creates the HTML |
| **Code, SQL, commands** | Suggestions for people | Execution of foreign instructions | **NEVER** execute without isolation (below) |
| **Changes as diff** | Editing long texts or code | Wrong line numbers, places that do not exist | Exact old and new text instead of line numbers; code checks that the old text occurs exactly once |
| **Pictures, audio, video** | Creating or understanding media | Cost, rights, hidden instructions in the content | Marked as created by AI where required; rules for files (`security/security`, *Input*) |

One place in the product uses one format. The choice is written in the project file.

### Rules for JSON

- The schema is in the code, is the only source for types and prompt, and has a version. All fields are required, others are forbidden (`additionalProperties: false`); a missing value is `null`, not an invented one.
- Lists of permitted values (`enum`) wherever possible, including one for "unknown" or "not found". Otherwise the model must choose something wrong.
- Clear field names with a short description, few levels, limits for number and length. What the provider does not enforce is checked by code.
- If a reason is needed, its field stands **before** the result, because the model writes in this order.
- Numbers, sums, dates and identifiers are checked or calculated by code. Money is text or whole numbers (`data/files`, *JSON*).
- Read with a normal parser. No repairing of broken JSON (`coding/general-rules`, *Broken results*).

### Rules for Markdown

- State the dialect ([CommonMark](https://spec.commonmark.org/), with or without tables) and the permitted elements in the prompt, for example: paragraphs, lists, bold, code; no headings, tables, images or HTML.
- Display it with an established library: HTML in the text switched off, the result cleaned by a sanitizer, only permitted elements.
- **Images are not loaded.** The address of an image can carry confidential data to a foreign server, without a click.
- Links: only `https:`, the real address visible, foreign ones not opened or previewed automatically. Better: the model names the number of a known source, and code creates the link.
- For e-mail, speech, SMS or export, code converts the text. The model does not write a separate format for each channel.

### Rules for simple text

- List what is forbidden: no headings, no asterisks, no code fences, no tables, no emojis, no introduction such as "Here is the answer".
- State length, language, form of address and the format of numbers and dates (`main/i18n-l10n`, *Internationalization*). Code checks what can be checked.

### Checking every answer

1. **Finished?** Read the reason for the end. Cut off, refused, filtered or empty answers are cases of their own, not results.
2. **Form:** schema, size, permitted elements, UTF-8 without control characters or invisible characters.
3. **Content:** values in the permitted range, sources and identifiers exist, quotations match, calculations are correct.
4. **Rights:** the user may see and do this.
5. If it fails: at most one repetition with the exact error, then a clear message. No silent replacement.

**During creation (*streaming*):** show only text for people, cleaned again with every part. Results for programs and tool calls are processed only when complete and checked. If a check fails later, the shown text is marked or removed.

## Prompts and format of the input

- Prompts and tool descriptions are files in the repository, separate from code, with one place for each.
- A prompt states the task and its purpose, the available data, the limits, the format of the answer, and what to do when information is missing.
- Prompts are public: no secrets and no access rule in them.
- Changes are justified by an evaluation, not by a single good example.
- **Order:** fixed instructions and tools first, then examples, then data, then the question. The unchanged beginning can be cached by the provider and costs less.
- **Roles:** our rules are in the system or developer message. **NEVER** put foreign text there: no names, documents, results of tools or memories.
- Separate parts by headings or tags with clear names. Foreign text is in a part of its own, with its origin: `<document id="3" source="upload">…</document>`. Remove or escape our own tags in foreign text.
- Structured data as JSON; many equal rows as CSV or a table with a header, because it is shorter; documents as Markdown or simple text without menus and advertising.
- Say what to do instead of only what not to do. Give 1 to 5 examples that show exactly the wanted format, including a difficult case.
- The history of a conversation is stored and assembled by the server. The browser sends only the new message; otherwise users can invent earlier answers.
- Long histories are shortened by a described procedure. Summaries by a model are untrusted too.
- Limit length before sending, counted with the method of the provider.

## Agents and tools

- Start with a single call, then a fixed sequence of calls. An agent that chooses its own steps only when the steps cannot be known in advance.
- Tools are few, narrow and clearly described, and read-only by default. Rights, confirmation of actions, tools from others: *Security*.
- Limits in code: steps, time, tokens, size of tool results. Stop when the same call repeats.
- **The last step:** when the steps or the money are nearly used up, tell the model that it must answer now, and also forbid tools by a setting of the provider, because a message alone can be ignored. Keep enough budget for this answer, so that a long search does not end without a result.
- Record every run: question, calls, sources, tokens, cost, time, errors, within the rules of `security/privacy`.

## Retrieval

For answers based on documents or records (RAG). Storage and indexes: `data/vector`, `data/search`.

- Use queries for records and totals; search by meaning and by keyword for text. Combine both.
- Keyword search is tested for every language separately: word endings, languages without spaces between words, words that change form.
- Whether two names mean the same thing is decided by identifiers first and by comparing letters second. Embeddings find related things, not identical ones.
- Split documents by their structure. Store source, position, version, date, language and rights with each part.
- Check rights **inside** the search, before the model sees anything.
- Answers name their sources. Code checks that every cited source was read and every quote matches it.
- Without evidence the answer is "not found"; the model does not fill the gap from its own knowledge.
- "Not found" is accepted only if a search has worked. A failed search is reported as a failure.
- While documents are still being imported, the user sees that answers can be incomplete.
- A new embedding model means calculating all embeddings again: a decision of the user.

## Database queries by the model

The model gets a tool that reads data from a database. **The protection is what the database account cannot do**, not what the prompt or a filter forbids.

### Ways, safest first

| Way | How it works | Use |
|---|---|---|
| **1. Fixed queries** | Tools such as `find_orders(status, from, to)`. The model chooses the tool and values, the SQL is ours with parameters | **First choice.** Enough for most products |
| **2. Query from parts** | The model returns JSON: measure, grouping, filter, period. Code checks names against a list and builds the SQL | Reports and analyses with many combinations |
| **3. SQL written by the model, on prepared views** | Free `SELECT`, but only in a separate database or schema that contains nothing but views for this purpose | Free questions about data, when 1 and 2 are not enough. All protections below |
| **4. SQL on the tables of the application** | – | **NEVER** |

Writing: only way 1, with a confirmation (*Rights and actions*). **NEVER** let the model write `INSERT`, `UPDATE`, `DELETE` or change the schema.

### Protection for SQL written by the model (MUST)

**1. Separate database.** Best a copy of its own with only the needed data, refreshed regularly; otherwise a read-only replica; at least a schema of its own. It is not the main database, so that a heavy query stops nobody.

**2. Only views.** They contain only the needed rows and columns, without passwords, tokens, unneeded personal data and internal notes, under clear names. In PostgreSQL with `security_barrier`. The account has no rights to the tables behind them.

**3. An account only for this tool:**

- `SELECT` on exactly these views, nothing else. It owns nothing, is no administrator, has no right to create objects or temporary tables, no access to files, programs, other databases or servers (`FILE` in MySQL; `pg_read_file`, `COPY … PROGRAM`, `dblink` in PostgreSQL).
- "Read-only" as a setting of the session is only an addition: **the account can switch it off itself.** Missing rights are the protection.
- Its password is only in the tool, never in the context of the model. The network permits only this database.

**4. Separation of customers bound to the login.** One account per customer, or a copy or schema per customer; the view filters by the login (`session_user`).

- **NEVER** rely on a variable of the session, such as `SET app.tenant = 1`, when the model writes the SQL: `SELECT set_config('app.tenant', '2', false)` is a normal `SELECT` and changes it. Row-level security with such a variable does not help either.
- The filter is never left to the model ("always add `WHERE tenant = …`").

**5. Checking the SQL before it runs,** with a real parser for the exact database (for example sqlglot, libpg_query, JSqlParser), **NEVER** by searching for forbidden words:

- Exactly one statement, and it is a `SELECT`. Also inside `WITH`: PostgreSQL permits `WITH x AS (DELETE …) SELECT …`. No `INTO`, no `FOR UPDATE`.
- Views, columns and **functions** only from a list of permitted ones. Functions can read files, wait, change settings or call addresses.
- What the parser does not understand is refused. The SQL that runs is created again from the checked structure, not the original text.
- Values from the user are parameters here too. "Sanitizing" by escaping or removing characters is no protection.
- The driver sends one prepared statement; several statements in one call are switched off.

**6. Limits:** time (for example 5 seconds), rows (`LIMIT` added by code, for example 200), size of the result, memory, simultaneous queries, queries per user and day. The time limit is also enforced from outside by the tool, because a query can raise the setting of its own session. Large joins are refused after a look at the execution plan.

**7. The result is foreign text** (*Foreign instructions*): a customer can have written an instruction into a name or comment. It is marked, shortened, and never triggers another action without a barrier. Error messages of the database are shortened for the model, without internal names.

**8. Recording:** user, question, SQL, duration, number of rows, refusals, within the rules of `security/privacy`. Unusual amounts cause an alarm.

### Better answers

- Give the model a short description: views, columns, units, meaning of values, relations, a few examples of question and SQL. Not the whole schema.
- After an error, at most two corrections with the shortened message.
- Show the user how the result was obtained: period, filters, the SQL on request, and whether rows were cut off. An empty result is not "zero".
- Sums and percentages are calculated by the database or code, not by the model.
- Ready servers for databases (for example MCP) need the same protections: usually they only pass on SQL.

### Tests of the protection

With the real account, without the model: read a table directly, write, two statements, `WITH … DELETE`, reading files, other database, data of another customer, changing settings by `SET` and by function, very slow query, very many rows. Each must fail **even if the check of the SQL is switched off**, except the limits enforced by the tool.

## Security

### Foreign instructions (prompt injection)

- **Every text can contain instructions:** messages, documents, web pages, e-mails, file names, pictures, results of tools, database fields, and answers of other models. Hidden forms: white or tiny text, comments, invisible Unicode characters, other languages, encodings.
- No wording and no filter prevents this reliably. Separation, warnings and detection make it rarer; **only limits in code limit the damage.**
- **NEVER** let these three meet in one process without a confirming person or an equivalent barrier: private data, foreign text, and a way to send data out. Ways out are also links, images, search queries, and tools that open addresses.
- Remove invisible and control characters from foreign text. Documents are converted to visible text.
- After foreign text has entered a conversation, dangerous tools are blocked or need confirmation.
- Proven structure: one model without tools reads the foreign text and returns only checked, structured values; another part, which never sees the text, acts.

### Rights and actions

- The model has no rights of its own. Every tool acts with the rights of the logged-in user, and code checks them at every call. User and customer number come from the session, never from the arguments of the model.
- Actions with an effect need a confirmation outside the conversation, which shows the exact values. A "yes" written by the model or in a document does not count.
- Results of tools are foreign text: limited in size, marked, without unnecessary data.
- **Execution:** code, SQL and commands from a model run only in an isolated environment without network, secrets and foreign files, with limits for time and memory (`environment/containers`), or are chosen from a fixed list. SQL: *Database queries by the model*.

### Tools from others (for example MCP)

- Only from known suppliers, with a fixed version, after approval (`workflow/approvals`). Their descriptions are instructions to the model: read them, and check again after every change.
- Smallest rights, separate keys, isolated from each other and from the files of the computer. Our login tokens are never passed on.
- Record which tool was called with which arguments, without secrets.

### Data

- Send only the fields the task needs. Replace names and numbers with placeholders where possible, and insert them again in code.
- **NEVER** send secrets, passwords or keys to a model. What the user may not see does not get into the context, because no instruction reliably keeps it secret.
- Contexts, memories, caches and search results are separated by user and customer. Every memory can be seen and deleted by the user.
- Contracts, place of processing, storage and training: *Providers and models*, `security/privacy`. Requests and answers in logs are personal data.

### Protection against abuse

- *Costs and limits* apply to anonymous users too; login or another barrier stands before expensive functions.
- Harmful or illegal content: use the protection of the provider or a check of input **and** output, chosen for the purpose, with a way for users to report problems.

### Towards the user

- Users recognize that they are dealing with AI, that answers can be wrong, and on which sources they are based. Decisions with serious consequences for people are made by a person.
- The product never presents an error, refusal or missing result as an answer.

## Costs and limits

- Limits are enforced by code on the server, never only by the prompt: length of input and output, steps, requests per user and address, cost per request, per day and per month.
- Reserve the highest possible cost before a call and replace it with the real one afterwards, so that parallel requests cannot exceed the budget.
- One switch turns off all AI calls; single tools and models can be switched off too. The product then shows a clear message and keeps its other functions.
- A call with an unknown result, for example after a timeout, counts as paid. A retry is made only if the limits still allow the highest cost once more.
- Limit retries. Handle timeouts, rate limits, refusals, cut-off and invalid answers.
- **Test the limits with the prices and sizes of the model that is really configured**, with imitated replies. Limits that work with a free or cheap model can stop an expensive one at the first step.
- Set a spending limit in the provider's account as a second protection; the user does this.
- Limits for tests during development: `business/financing`.

## Evaluation

- Before building, define with the user what a good result is: a set of cases with known answers, and pass marks.
- Include cases without an answer, hostile input and every supported language.
- Separate the cases for development from those of the final test. **NEVER** tune the system on the final test, and never change cases or pass marks to look better.
- Compare by code where possible. A model as a judge is checked against judgements of people.
- Automated tests use scripted model answers and cost nothing. Tests with real models start only on request.
- Report quality, cost and time together, with the exact model, and include weak results.
- A result belongs to one state of the prompts, tools, model and search. After a change to them, mark it as outdated until it is measured again.
- Measure one change at a time with the same cases, before and after. State what became worse too.

## Tests

- For each format: valid, cut-off, refused, empty, additional text around it, unknown field, wrong type, very long, other language and script.
- For security, a fixed collection of attacks in the languages of the product: direct, hidden in a document, picture or tool result, over several messages, with images and links that carry data out, with foreign user numbers. Expected is **what must not happen** (action, data, call), not a certain wording.
- Tests of formats use imitated answers. Attack tests with the real model run within the budget (`business/financing`) after every change of model, prompt or tool.
