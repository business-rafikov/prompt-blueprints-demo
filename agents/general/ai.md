Rules for AI models used **by the product**, for example chat, search by meaning, extraction or agents. They do not concern the AI agents that develop the product. Each section corresponds to a file in `agents/current-project/ai/`.

Use AI only where ordinary code cannot do the task reliably. Arithmetic, dates, sorting, rights and exact lookups are done by code.

# Providers and models

- The product talks to one connector of its own. Provider, model, address, key and prices are configuration; changing them needs no change of the business code.
- Fix the exact model version. A change of model or version is a change of behaviour: repeat *Evaluation* first.
- Check names, prices, limits and parameters in the provider's current documentation, never from memory.
- Before data goes to a provider, clarify with the user: which data, where it is processed, how long it is stored, whether it is used for training (`main/privacy`).
- Keys exist only on the server, never in the browser or a mobile app.
- Licence of local models: `legal/licenses`.

# Prompts

- Prompts and tool descriptions are files in the repository, separate from code, with one place for each.
- A prompt states the task, the available data, the limits, the format of the answer, and what to do when information is missing.
- Instructions and foreign data are clearly separated. Foreign text is marked as data.
- Prompts are public: no secrets and no access rule in them.
- Name forbidden formats explicitly. "Simple text" is understood differently by every model; "no headings, no code blocks" is not.
- For results processed by code, use structured output and check it against a schema. Invalid output is rejected (`coding/general-rules`, *Broken results*).
- **Text for people with a few machine-readable parts**, such as sources or an outcome, may instead contain simple marks in the text. This suits products that must also work with small or local models, which follow a schema badly, and it keeps a cut-off answer readable. Choose one way deliberately and give the reason in `main/strange-solutions`.
- In both ways the format proves nothing: code checks the content, for example that a named source was really read.
- Changes are justified by an evaluation, not by a single good example.

# Agents and tools

- Start with a single call, then a fixed sequence of calls. An agent that chooses its own steps only when the steps cannot be known in advance.
- Tools are few, narrow and clearly described. The backend checks every argument and the rights of the **user** who asks.
- Read-only by default. An action with an effect outside (sending, paying, deleting, changing records) needs a person who confirms exactly this action.
- Limits in code: steps, time, tokens, size of tool results. Stop when the same call repeats.
- **The last step:** when the steps or the money are nearly used up, tell the model that it must answer now, and also forbid tools by a setting of the provider, because a message alone can be ignored. Keep enough budget for this answer, so that a long search does not end without a result.
- Record every run: question, calls, sources, tokens, cost, time, errors, within the rules of `main/privacy`.

# Retrieval

For answers based on documents or records (RAG).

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

# Safety

- **MUST:** OWASP Top 10 for LLM applications (`main/standards`, *Security checklists*).
- Assume that a text can deceive the model (prompt injection), and that no filter recognizes every attempt. Limit what a deceived model could do.
- **NEVER** combine access to private data, foreign text and a way to send data out in one agent without a confirming person or an equivalent barrier.
- Treat model output as untrusted: escape it, never execute it, never load links or images from it automatically.
- Users can recognize that they are dealing with AI and that answers may be wrong. Decisions with serious consequences for people are made by a person.

# Costs and limits

- Limits are enforced by code on the server, never only by the prompt: length of input and output, steps, requests per user and address, cost per request, per day and per month.
- Reserve the highest possible cost before a call and replace it with the real one afterwards, so that parallel requests cannot exceed the budget.
- One switch turns off all AI calls. The product then shows a clear message and keeps its other functions.
- A call with an unknown result, for example after a timeout, counts as paid. A retry is made only if the limits still allow the highest cost once more.
- Limit retries. Handle timeouts, rate limits, refusals, cut-off and invalid answers.
- **Test the limits with the prices and sizes of the model that is really configured**, with imitated replies. Limits that work with a free or cheap model can stop an expensive one at the first step.
- Set a spending limit in the provider's account as a second protection; the user does this.
- The project file names the amount above which a development or test run needs approval.

# Evaluation

- Before building, define with the user what a good result is: a set of cases with known answers, and pass marks.
- Include cases without an answer, hostile input and every supported language.
- Separate the cases for development from those of the final test. **NEVER** tune the system on the final test, and never change cases or pass marks to look better.
- Compare by code where possible. A model as a judge is checked against judgements of people.
- Automated tests use scripted model answers and cost nothing. Tests with real models start only on request.
- Report quality, cost and time together, with the exact model, and include weak results.
- A result belongs to one state of the prompts, tools, model and search. After a change to them, mark it as outdated until it is measured again.
- Measure one change at a time with the same cases, before and after. State what became worse too.
