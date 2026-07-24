# quality-translation

A Claude Code skill that translates documents and text with real translation quality, not word-for-word conversion. Covers Catalan, English, Spanish, French, and German.

It focuses on the failure mode most translation tools have: producing text that's technically correct word-by-word but reads as foreign, stilted, or calqued, especially between closely related languages like Catalan and Spanish. The skill builds a glossary before translating long documents, checks a list of known false-friend traps per language pair, and always does a self-review pass before delivering a translation.

## Install

In Claude Code, run:

```
/plugin marketplace add VictorPaniello/quality-translation
/plugin install quality-translation-plugin@quality-translation
/reload-plugins
```

## Use

Just ask Claude to translate something between any of the five supported languages, in a chat message or by pointing at a file. The skill triggers automatically; see `plugins/quality-translation-plugin/skills/quality-translation/SKILL.md` for the exact triggering conditions and workflow.

## Structure

```
.claude-plugin/marketplace.json                              marketplace catalog
plugins/quality-translation-plugin/.claude-plugin/plugin.json plugin manifest
plugins/quality-translation-plugin/skills/quality-translation/
  SKILL.md                                                    the skill itself
  references/common-pitfalls.md                               known false-friend/calque traps per language pair
  references/flagged-terms.md                                 empty log template for tracking your own corrections over time
```

## Contributing

Corrections and new false-friend/calque entries for `common-pitfalls.md` are welcome via pull request.
