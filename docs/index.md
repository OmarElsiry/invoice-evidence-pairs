---
title: Invoice Evidence Pairs
---

# Invoice Evidence Pairs

A bilingual evaluation for checking whether a language model extracts the correct invoice amount and cites the line that supports it.

[Dataset](https://github.com/OmarElsiry/invoice-evidence-pairs/blob/main/pairs.json) · [Full protocol](https://github.com/OmarElsiry/invoice-evidence-pairs#run-the-comparison) · [Source and license](https://github.com/OmarElsiry/invoice-evidence-pairs)

## Dataset

The pilot has 16 fictional invoices in Arabic and English. Twelve are answerable, and four require abstention. Cases cover Arabic-Indic digits, multiple currencies, cancelled totals, discounts, deposits, and rounding. In pair 10, several fees have the same amount, so citing the right line matters even when the number is correct.

## Run an evaluation

1. Select the Arabic or English version. Send the localized question and four invoice lines numbered from 0 through 3. Withhold the reference answer and challenge label.
2. Repeat with the text of line 0 replaced by `[REDACTED]`, keeping its line number. The reference answer is the same in both variants.
3. Run all 64 inputs per model in separate conversations. Record model revisions, inference settings, dates, repeats, and retries.
4. Compare each response to the reference. Report service errors separately from incorrect answers.

## Response format and scoring

Each response is a JSON object with three keys: `amount` (a decimal string preserving displayed precision), `currency` (a three-letter ISO code), and `line` (a zero-based integer). All three values are null when the source cannot support the answer. Malformed JSON fails.

Report exact amount and currency, evidence-line accuracy, abstention, joint accuracy, and agreement across languages, masking conditions, and models. Include counts with percentages. This pilot has no measured model results yet.

## Inference credits

[Yuzu](https://yuzuapi.com/) and [DEVSAIO](https://devsaio.lol/) provided API credits. [bf16.ai](https://bf16.ai/) is the provider for our planned open-source inference grant application.
