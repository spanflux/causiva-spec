# The Causiva language

A small, fixed language for saying where a claim came from and whether it&nbsp;holds&nbsp;up.

Version 0.1 gives every checked number, quote and citation in a document one of four results: **Matches**, **Doesn't match**, **No source found** or **Your input**, each with the evidence&nbsp;behind&nbsp;it.

- The&nbsp;spec:&nbsp;[SPEC.md](SPEC.md)
- The check record schema&nbsp;(JSON):&nbsp;[schema/check-record-0.1.json](schema/check-record-0.1.json)
- An open checker that writes these records: [Causiva Check](https://github.com/spanflux/causiva-check) (Apache 2.0), `pip install causiva-check`

**Version 0.1**, December 19, 2026: the first public version. Changes to the language come as new versions; a check record always names the version&nbsp;it&nbsp;follows.

Questions and suggestions: open a GitHub issue, or write&nbsp;to&nbsp;hello@causiva.io.

Causiva is a product of Spanflux LLC. The spec is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)&nbsp;(see&nbsp;[LICENSE](LICENSE)).
