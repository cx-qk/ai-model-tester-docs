# AI Model Tester

**Find out which AI model you're actually using.**

[AI Model Tester](https://aimodeltester.com/) is a free web app that estimates which model is behind a chatbot, API reseller, aggregator, or app. It compares replies to short integer prompts with fingerprints from known models, then ranks the closest matches.

**Website: [aimodeltester.com](https://aimodeltester.com/)**

Free to use. No login required. The chat-reply detector needs no API key.

## What it helps you check

- **Is an API reseller or gateway watering down the service?** Test whether a third-party relay or gateway is actually serving the model it advertises.
- **What does an aggregator API really deliver?** Estimate which model is answering requests behind a shared API.
- **Which model is an app hiding?** Uncover the likely underlying model in wrappers and apps that hide or rename model names.
- **Did a provider silently switch models?** Keep a baseline and rerun the test after an update.
- **Are two chat products using the same model?** Compare their rankings against the same reference library.

## Highlights

- **Up to 95%+ detection accuracy**, as reported by the project. Actual accuracy depends on reply quality, provider settings, and whether the tested model version is covered by the reference library.
- **Free, no login, no API key needed** for the chat-reply detector. Copy the prompts, send them in a fresh chat, and paste the replies.
- **Three replies are enough** for a full test. One or two replies can produce a partial ranking with **Force detection**.
- **More than a model-name check.** Reply patterns are scored for number frequency, position, and order rather than trusting the advertised model ID.
- **Private by design for chat tests.** Reference data is downloaded and replies are scored in your browser; replies remain in the current tab's temporary state and are cleared on reload.
- **Browser-side API endpoint testing** for developers who have their own endpoint, model ID, and key.

## Tools

| Tool | What it does | Link |
| --- | --- | --- |
| Model fingerprint detector | Compare chat replies with known model fingerprints | [Open detector](https://aimodeltester.com/) |
| API endpoint tester | Collect replies from an endpoint and rank the closest model match | [Open API tester](https://aimodeltester.com/api-key-tester) |
| API connection check | Check an API key and list the models an endpoint reports | [Open API check](https://aimodeltester.com/api-key-check) |
| API Playground | Send messages and compare model responses | [Open Playground](https://aimodeltester.com/api-playground) |
| Sample Library | See which model versions are in the reference bank | [Browse library](https://aimodeltester.com/models) |

## Quick start

### Test a chat app or chatbot

1. Open the [detector](https://aimodeltester.com/).
2. Copy one prompt from each of the three cards. Send each prompt in a separate fresh chat with the same model.
3. Wait for the full reply, then paste it into the card that supplied the prompt. Keep the numbers in the original order.
4. Select **Detect**. The ranking shows the closest matching model versions in the reference library.

With one or two complete replies, select **Force detection** for an early ranking.

### Test an API endpoint

1. Open the [API tester](https://aimodeltester.com/api-key-tester).
2. Enter your endpoint URL, API key, and model ID or deployment alias.
3. Select **Check model fingerprint**. The tester sends three generation requests and scores the replies when they arrive.

## How it works

Each test prompt asks a model to choose roughly 300 integers from 1 to 355. Different models tend to prefer different numbers and produce different patterns in their sequences. AI Model Tester extracts features from those replies:

- **Frequency**: which numbers a model chooses and how often.
- **Position**: where values tend to appear within a reply.
- **Order and sequence**: step sizes, repeats, correlations, and transitions.

The detector compares those features with reference replies from known model versions and ranks the closest matches. With three usable replies and compatible calibration, it can also show relative confidence among the candidates in the current reference bank.

The reference library contained **83 model versions across 16 families and 3,565 reference replies** when this document was prepared. Coverage changes as new models are added. See the [Sample Library](https://aimodeltester.com/models) for the live list.

## Accuracy and limitations

- The project reports detection accuracy of **up to 95%+**. This is not a guarantee for every model, provider, or test run.
- Results depend on complete replies, matching chat settings, and whether the exact model version is in the reference bank.
- Closely related versions can trade places. If the exact model is absent, the closest listed model can rank first.
- The result is a fingerprint-based estimate, not proof of a provider's internal routing or intent. Use three complete replies and repeat the test before drawing conclusions.
- Partial replies or replies produced by code may be rejected as insufficient evidence.

## Privacy

For chat-reply tests, AI Model Tester downloads reference data and scores the pasted replies in your browser. The replies stay in the current tab's temporary state and are cleared when you reload the page. API tests send requests from your browser directly to the endpoint you choose.

Read the official [Privacy Policy](https://aimodeltester.com/privacy) and [Terms of Use](https://aimodeltester.com/terms) for the full details.

## Documentation

- [Quick start](docs/quick-start.md)
- [How it works](docs/how-it-works.md)
- [FAQ](docs/faq.md)
- [Privacy and data handling](docs/privacy-and-data.md)
- [Official documentation](https://aimodeltester.com/docs)

## Repository scope

This is the public documentation repository for AI Model Tester. It contains the project overview and basic guides only. The hosted application and its full implementation are available at [aimodeltester.com](https://aimodeltester.com/). The documentation in this repository is open source under the [MIT License](LICENSE).

## Credits and acknowledgements

AI Model Tester builds on open research and open-source work in model fingerprinting:

- [Dubias](https://github.com/Ikaleio/dubias), formerly LM Fingerpoint Detector / LM Fingerprint Detector, provides scoring code and reference-material ideas.
- [ModelTrace](https://github.com/xqy2006/ModelTrace) contributed algorithm ideas and original data used upstream.
- [HLWY AI Checker](https://github.com/hanlinwenyuan/hlwy-ai-checker) inspired the approach of comparing number-choice patterns from official and third-party APIs.

## Links

- **Website**: [https://aimodeltester.com/](https://aimodeltester.com/)
- **Model detector**: [https://aimodeltester.com/](https://aimodeltester.com/)
- **API tester**: [https://aimodeltester.com/api-key-tester](https://aimodeltester.com/api-key-tester)
- **Sample Library**: [https://aimodeltester.com/models](https://aimodeltester.com/models)
- **Official docs**: [https://aimodeltester.com/docs](https://aimodeltester.com/docs)
