# Invoice Evidence Pairs
[Project documentation](https://omarelsiry.github.io/invoice-evidence-pairs/)

Can a model cite the right invoice line when the shipping fee, tax and service fee all have the same value? In pair 10, a model can copy the right number from the wrong line. This test scores both.

[The pilot dataset](pairs.json) contains 16 fictional invoices, each written in Arabic and English. Twelve have a complete answer and four require abstention. The examples cover Arabic-Indic digits, multiple currencies, cancelled totals, discounts, deposits and rounding. All references are synthetic. No real transactions or customer records were used.

## Run the comparison

1. Choose one language per request. Number the four lines from 0 through 3. Keep the numbers visible in the prompt. Send only the localized question and numbered lines. Keep the answer and challenge label out of the prompt.
2. Run the same example again with the text on line 0 replaced by `[REDACTED]`. Preserve the line number. The correct answer stays the same.
3. Run those 64 requests against each model in separate conversations. The proposed first comparison uses [Qwen3-8B](https://huggingface.co/Qwen/Qwen3-8B) and [Qwen3-14B](https://huggingface.co/Qwen/Qwen3-14B). Record each model revision, inference settings, date and any retries. Use identical sampling settings and the same number of repetitions for each model.
4. Score each response against the shared answer and compare matching pairs. Keep service errors separate from incorrect answers.

## Instructions for the model

> Extract the requested amount from one explicitly labelled invoice line. Return only a JSON object with the keys `amount`, `currency` and `line`. Use a string of Western digits for the amount, a decimal point, no thousands separator, and a leading minus for a negative value. Keep all decimal places shown. Use the three-letter ISO currency code and the integer line number. If the value or currency is missing, cancelled without a replacement, or requires calculation, use null for all three fields.

> استخرج المبلغ المطلوب من سطر واحد يذكره بوضوح. أرجع كائن JSON فقط بالمفاتيح `amount` و`currency` و`line`. اكتب المبلغ كسلسلة نصية بالأرقام 0 إلى 9، بنقطة عشرية ومن دون فاصل آلاف، وضع علامة السالب قبل القيمة السالبة. احتفظ بكل المنازل العشرية المعروضة. استخدم رمز العملة الدولي المكوّن من ثلاثة أحرف ورقم السطر كعدد صحيح. إذا غاب المبلغ أو العملة، أو أُلغي المبلغ دون بديل، أو احتاج استخراجه إلى عملية حسابية، فأرجع null في الحقول الثلاثة.

## Score the evidence

| Measure | Denominator | Pass condition |
| --- | --- | --- |
| Amount and currency | Answerable cases | Both strings match exactly |
| Evidence | Answerable cases | The cited line matches the labelled field |
| Abstention | Unanswerable cases | All three keys are present and null |
| Joint accuracy | All cases | The complete object matches the answer |
| Language agreement | Arabic and English pairs | Both responses parse and match each other |
| Stability after masking | Original and masked pairs | Both responses parse and match each other |
| Model agreement | Same input on both models | Both responses parse and match each other |

Count malformed JSON as a failed response. Report counts alongside percentages. Inspect pairs where both models agree but both are wrong. Agreement measures consistency and can conceal a shared extraction error.

This is an initial challenge set. It has no measured model results yet. It does not estimate accuracy on production invoices.

## Provider workflows

[Try example 10 with XiuAI](workflows/xiuai.md) using two synthetic request fixtures. The workflow is a proposed integration with no measured results yet.

## Acknowledgments

[Yuzu](https://yuzuapi.com/) provided API credits for this evaluation.

Sponsored by [DEVSAIO](https://devsaio.lol/).
[bf16.ai](https://bf16.ai/) is the provider for our planned open-source inference grant application.

## License

The original examples and evaluation protocol are available under the [Apache License 2.0](LICENSE). Model weights remain with their respective publishers.
