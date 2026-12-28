# Synthetic datasets

Rules for invented data for tests, demos, screenshots and evaluation. Each dataset is described by one file in `agents/current-project/synthetic-datasets/`; the data itself is stored elsewhere in the repository or generated.

## Content

- **NEVER** use real personal data, not even changed or "anonymized", nor material protected by copyright. Everything is invented and clearly recognizable as such.
- Use values that cannot belong to anybody: domains such as `example.com`, telephone numbers reserved for fiction, invalid tax and bank numbers. Check that invented company names do not exist.
- Label the dataset as synthetic wherever people see it.
- Do not connect bad behaviour with a nationality, language, gender or religion; spread it evenly.
- Realistic in the points that matter: amounts, distribution, languages, missing values, mistakes, very long and very short values.

## Generation

1. Code generates a clean and consistent basis from a fixed seed. The same seed gives the same data.
2. All files and records are produced from this basis, so that they fit together.
3. Errors are planted deliberately, and each is recorded in an **answer key**: identifier, kind, place, correct value, explanation.

- Numbers, dates and errors come from code, never from a language model. A model may write free text, which is checked against the basis.
- Create a small sample first. The full dataset follows after the user approves it.
- A program checks that the dataset contains exactly the planted errors and no others.

## Use

- The answer key and test questions are stored where the tested system cannot read them.
- The product works without the dataset. Demo data never gets into production by itself. Demo profile of mobile apps, in separate storage: `main/mobile`.
- Large datasets are generated or stored outside git, unless the project file permits it.

## Description

Purpose, size, languages, planted errors, seed, command to generate it, where it is stored, licence, known differences from reality.
