---
name: quality-translation
description: Translate documents and text between Catalan, English, Spanish, French, and German with real translation quality, not word-for-word conversion. Use this skill whenever the user asks to translate, "tradueix", "traduce", "traduis", "übersetze" anything, or mentions converting a document/paragraph/email/report from one of these five languages to another, even if they don't use the word "translate" explicitly (e.g. "can you put this in English for me", "necessito això en francès", "pásamelo al alemán"). Also use it when the user pastes text in one language and asks for it in another, or points to a file (docx, md, txt, pdf) to translate. Especially important whenever literal/calqued phrasing would sound wrong, this skill actively avoids translationese.
---

# Quality Translation (CA / EN / ES / FR / DE)

## Why this skill exists

Machine-literal translation produces text that is *technically* correct word-by-word but reads as foreign, stilted, or occasionally nonsensical, especially between closely related languages like Catalan and Spanish, where false friends and calques are easy to produce and easy to miss. The point of this skill is to translate meaning and register, not tokens: a native reader of the target language should not be able to tell the text was translated.

## Step 1: Establish source, target, and register

- Confirm (or infer confidently from context) the source and target language among the five supported: Catalan, English, Spanish, French, German. If the user asks for a sixth language, do your best but tell them explicitly that quality is not backed by this skill's tuning.
- Register defaults to informal second person singular in every target language (tu / you / tú / tu / du, never vostè/usted/vous/Sie), per the user's standing global preference. Only switch to formal register if the user explicitly asks for it for a specific document (e.g. a legal contract or an email to a stranger); ask if it's genuinely ambiguous (e.g. a business letter to an unknown client).
- Informal register is not just about avoiding formal pronouns when the source happens to use one, it's an active choice. Source text is often impersonal or passive by default (English especially: "the document is attached", "feedback will be requested"), and a literal translation carries that impersonality straight through into the target language, even when it never triggered vostè/usted/vous/Sie in the first place. Look for these spots and rephrase to address the reader directly when the genre allows it (e.g. German "Der Bericht ist angehängt" to "Du findest den Bericht im Anhang", Catalan/Spanish/French equivalents likewise); that's what actually makes a translation read as informal, not just the absence of formal pronouns.
- If the document has a clear addressee or genre (marketing copy, legal text, a casual chat message, technical documentation), let that shape tone and vocabulary choices, not just literal register.

## Step 2: Build a mental glossary before translating anything long

For documents longer than a couple of paragraphs, skim the whole thing first and note:
- Proper nouns, product/brand names, and technical terms that must stay consistent throughout (don't translate a term one way in paragraph 2 and differently in paragraph 5).
- Any term that has no clean equivalent and needs a deliberate choice: keep it untranslated, gloss it, or paraphrase it.

This avoids the common failure mode where a long document drifts in terminology as it goes, because it was translated sentence by sentence with no memory of earlier choices.

## Step 3: Translate for meaning

- Read a full sentence (or clause) for its meaning before producing the target-language version, don't transliterate structure. Word order, idioms, and sentence rhythm differ across these five languages; forcing source-language syntax onto the target is the single biggest tell of a bad translation.
- Watch especially for false friends and calques between closely related pairs (Catalan/Spanish, Spanish/French, English/German loanwords). See `references/common-pitfalls.md` for a working list of traps per language pair; check it whenever the pair involved has entries there.
- Also check `references/flagged-terms.md`, a log of specific words the user has corrected in past sessions. Treat every entry there as a confirmed correction for that language pair, not just a general tip.
- Idioms and fixed expressions get replaced with the target language's equivalent idiom or a natural paraphrase, not a literal rendering.
- Preserve formatting (headings, lists, bold/italic, code blocks, links) exactly: translate the prose inside it, not the markup.

## Step 4: Self-review before delivering (always do this pass)

Once you have a draft translation, re-read it independently against the source, as if you were a native-speaking editor, and check for:
1. Calques: any phrase that only makes sense if you mentally translate it back to the source language.
2. Nonsense or awkward phrasing: anything a native speaker would stumble on.
3. Terminology consistency: the glossary terms from Step 2 used the same way everywhere.
4. Lost nuance: tone, emphasis, or hedging from the source that got flattened.
5. Register consistency: informal throughout (or formal throughout, if that was the explicit choice), not mixed.

Fix anything you find. Don't present the first draft as final: the value of this skill is in this review pass, so don't skip it even for short texts, it's cheap and catches the failure mode a single-pass translation is prone to.

Also avoid double hyphens (`--`) and em dashes in the translated output; use normal punctuation instead (comma, semicolon, parentheses, or a period). Overuse of em dashes is one of the more recognizable tells of AI-generated text, and a translation should read as if a native speaker wrote it directly, not as if it passed through a machine.

## Step 5: Output handling

- Pasted text: reply with the translated text directly in the conversation.
- File input: after translating, ask the user where they want the result saved, a new file with a language suffix (e.g. `report.md` to `report_en.md`) or an overwrite of the original, before writing anything. Never overwrite silently.

## Step 6: Log corrections as they happen

Whenever the user flags a word or phrase as wrong, odd-sounding, or misspelled, whether right after you deliver a translation or in a later message about a past one, add it to `references/flagged-terms.md` before moving on. This is what makes the skill improve session over session instead of repeating the same mistake. Append a new row (date, language pair, the flagged term, why it was wrong, the correction, and any useful context); never edit or delete a past entry, even if a later correction seems to contradict it, note the conflict instead so nothing gets silently lost.

## Reference

- `references/common-pitfalls.md`: known false-friend and calque traps between these language pairs. Check it during Step 3 for the relevant pair; it's short enough to skim in full.
- `references/flagged-terms.md`: living log of corrections the user has made in past sessions. Check it during Step 3 and Step 4, and append to it per Step 6.
