# AI

How the product and an AI model exchange data: **formats** of input and output, and **security** of the exchange. Choice of models, tools, retrieval, costs and evaluation: area `ai`.

**MUST:** follow the OWASP Top 10 for LLM applications (`main/standards`, *Security checklists*), the OWASP cheat sheets on [prompt injection](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html) and, if used, on [MCP](https://cheatsheetseries.owasp.org/cheatsheets/MCP_Security_Cheat_Sheet.html), and the documentation of the provider for the exact model.

## Two principles

1. **A format proves nothing about the content.** Valid JSON can contain wrong or invented values. Code checks both.
2. **Everything that comes from a model is untrusted,** like the input of an unknown user. Everything that goes into a model can change its behaviour.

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
| **Pictures, audio, video** | Creating or understanding media | Cost, rights, hidden instructions in the content | Marked as created by AI where required; rules for files (`main/security`, *Input*) |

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
- State length, language, form of address and the format of numbers and dates (`i18n-l10n/internationalization`). Code checks what can be checked.

### Checking every answer

1. **Finished?** Read the reason for the end. Cut off, refused, filtered or empty answers are cases of their own, not results.
2. **Form:** schema, size, permitted elements, UTF-8 without control characters or invisible characters.
3. **Content:** values in the permitted range, sources and identifiers exist, quotations match, calculations are correct.
4. **Rights:** the user may see and do this.
5. If it fails: at most one repetition with the exact error, then a clear message. No silent replacement.

**During creation (*streaming*):** show only text for people, cleaned again with every part. Results for programs and tool calls are processed only when complete and checked. If a check fails later, the shown text is marked or removed.

## Format of the input

- **Order:** fixed instructions and tools first, then examples, then data, then the question. The unchanged beginning can be cached by the provider and costs less.
- **Roles:** our rules are in the system or developer message. **NEVER** put foreign text there: no names, documents, results of tools or memories.
- Separate parts by headings or tags with clear names. Foreign text is in a part of its own, with its origin: `<document id="3" source="upload">…</document>`. Remove or escape our own tags in foreign text.
- Structured data as JSON; many equal rows as CSV or a table with a header, because it is shorter; documents as Markdown or simple text without menus and advertising.
- Say what to do instead of only what not to do. State the purpose, limits, the behaviour for missing information, and 1 to 5 examples that show exactly the wanted format, including a difficult case.
- The history of a conversation is stored and assembled by the server. The browser sends only the new message; otherwise users can invent earlier answers.
- Long histories are shortened by a described procedure. Summaries by a model are untrusted too.
- Limit length before sending, counted with the method of the provider.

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
- **Execution:** code, SQL and commands from a model run only in an isolated environment without network, secrets and foreign files, with limits for time and memory (`main/containers`), or are chosen from a fixed list. For queries: read-only account, permitted tables, limited number of rows.

### Tools from others (for example MCP)

- Only from known suppliers, with a fixed version, after approval (`main/approvals`). Their descriptions are instructions to the model: read them, and check again after every change.
- Smallest rights, separate keys, isolated from each other and from the files of the computer. Our login tokens are never passed on.
- Record which tool was called with which arguments, without secrets.

### Data

- Send only the fields the task needs. Replace names and numbers with placeholders where possible, and insert them again in code.
- **NEVER** send secrets, passwords or keys to a model. What the user may not see does not get into the context, because no instruction reliably keeps it secret.
- Contexts, memories, caches and search results are separated by user and customer. Every memory can be seen and deleted by the user.
- Contracts, place of processing, storage and training: `ai/providers-and-models` and `main/privacy`. Requests and answers in logs are personal data.

### Protection against abuse

- Limits for length, number, steps and cost (`ai/costs-and-limits`), also for anonymous users; login or another barrier before expensive functions.
- Harmful or illegal content: use the protection of the provider or a check of input **and** output, chosen for the purpose, with a way for users to report problems.
- One switch turns off AI, single tools or a model (`ai/costs-and-limits`).

### Towards the user

- Users recognize that they are dealing with AI, that answers can be wrong, and on which sources they are based. Decisions with serious consequences for people are made by a person.
- The product never presents an error, refusal or missing result as an answer.

## Tests

- For each format: valid, cut-off, refused, empty, additional text around it, unknown field, wrong type, very long, other language and script.
- For security, a fixed collection of attacks in the languages of the product: direct, hidden in a document, picture or tool result, over several messages, with images and links that carry data out, with foreign user numbers. Expected is **what must not happen** (action, data, call), not a certain wording.
- Tests use imitated answers (`main/qa`). Attack tests with the real model run within the budget (`main/financing`) after every change of model, prompt or tool.
