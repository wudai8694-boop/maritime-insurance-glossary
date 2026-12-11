# Maritime Insurance Glossary

A bilingual (English / Traditional Chinese) glossary of marine insurance and shipping terms.

## Why this project exists

Marine insurance and shipping terminology is dense, and reliable English–Chinese references are scattered across textbooks, policy wordings and industry documents. This project collects the core terms in one structured, openly editable file so that students and early-career practitioners in Taiwan and elsewhere can look them up quickly.

## What is included

- `glossary.csv` — one term per row, with the English term, the Traditional Chinese term, a short English definition, and a category.

Current categories:

| Category | Description |
|---|---|
| Average | Partial-loss and general-average concepts |
| Cover | Types of policies and coverage clauses |
| Cargo | Cargo insurance terms |
| Hull | Hull and machinery insurance terms |
| Liability | P&I and liability concepts |
| Claims | Claims handling and settlement |

## File format

`glossary.csv` is UTF-8 encoded with the following columns:

```
term_en,term_zh,definition_en,category
```

## How to use

- Open `glossary.csv` in Excel, Google Sheets, or any text editor.
- If Chinese characters look garbled in Excel, import the file as UTF-8.

## Roadmap

- [ ] Expand to 100+ core terms
- [ ] Add Institute Clauses references (ICC A/B/C, Institute Time Clauses)
- [ ] Add Incoterms-related insurance terms
- [ ] Add short example sentences for each term

## Contributing

Corrections and additions are welcome. Please open an issue or a pull request. For each new term, include the English term, the Traditional Chinese term, a short definition, and a category. Please cite a source when proposing a correction.

## Disclaimer

This glossary is for educational reference only. It is not legal or insurance advice. Always refer to the actual policy wording and governing law for any real case.

## License

MIT License
