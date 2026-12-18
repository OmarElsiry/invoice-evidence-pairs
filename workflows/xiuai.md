# Testing invoice evidence with XiuAI

In example 10, tax, shipping and the service charge each cost 15 riyals. A model can return the correct amount even if it extracts the wrong row. This proposed workflow checks which line it actually cites. The request fixtures are available for inspection. No live run or sponsorship is claimed.

## Try one pair

1. Check the [model catalog](https://xiu.ai/pricing) and [API setup instructions](https://docs.xiu.ai/en/router/quickstart). Use a restricted key with a small spending limit. Model calls may cost money. Keep the key in your local client's secret store.
2. In an HTTP client, select POST, set the URL to `https://router-api.xiu.ai/v1/chat/completions`, select bearer authentication and send [the English request](xiuai-10-en.json) as JSON. Check that the model ID is available to your key first.
3. Parse the assistant message as JSON. The expected object is `{"amount":"15.00","currency":"SAR","line":2}`. A line of 1 or 3 fails evidence scoring, even with a correct amount.
4. Repeat with [the Arabic request](xiuai-10-ar.json) in a fresh conversation. In both inputs replace only the text after `0 ` on the customer reference line with `[REDACTED]` and repeat. Compare all four outputs against the answer and each other.

## Integration plan

The first comparison will use two available text models, initially targeting `qwen4-max` and `deepseek-v4.1-flash-1214`. Keep the two models' outputs separate. For each [example](../pairs.json), substitute its question and numbered lines into the corresponding language fixture. Exclude the labels and answer. Use the [same scoring rules](../README.md#score-the-evidence) throughout.

A complete run uses 16 examples × 2 languages × 2 masking conditions × 2 models, or 128 independent requests. Up to eight runs in the first month would use 1,024 calls. Stop at the approved budget. Log the model IDs, date, settings, token usage and service errors. If a model changes, start a new comparison.

The proposed first report will give the number of exact matches, incorrect citations and correct abstentions for each language and condition. It will include the run settings and any missing cases so readers can reproduce the comparison. The sample is too small to support a general ranking of models.
