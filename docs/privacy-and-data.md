# Privacy and data handling

This page summarizes the public behavior described on the AI Model Tester website. The official [Privacy Policy](https://aimodeltester.com/privacy) and [Terms of Use](https://aimodeltester.com/terms) are the authoritative documents.

## Chat-reply detector

- The detector downloads the reference data and scores pasted replies in your browser.
- Replies stay in the current tab's temporary state.
- Reloading the page clears the replies and generates new prompts.
- The chat product you copied the replies from handles the original conversation under its own privacy settings.

## How API requests travel

**Browser → AI Model Tester proxy → your chosen HTTPS endpoint.** The proxy receives the API key and request, forwards them to the endpoint and streams the response back. The proxy code does not save keys, request bodies or replies. The endpoint operator processes the request under its own policies.

| Tool | What the proxy forwards | What the browser keeps |
| --- | --- | --- |
| API Model Tester | The key and a model-list request, or the key, model ID and test prompts for detection | Connection settings, key and replies in temporary tab memory. Refresh to clear them. |
| API Key Check | The key and a model-list request, with no generation prompts | The key in the open form. The tool does not save it to browser storage. |
| API Playground | The key, model ID, relevant chat messages and any included attachments or tool results | Saved connections, keys and chats in local storage. |

The browser computes the fingerprint and ranking for both pasted replies and API tests. When a match is found, the site counts the test mode and top model ID. These counters exclude the key, endpoint URL, prompts and replies.

## Removing Playground data

Delete a provider in **Settings → Models** to remove its connection and saved key. Use **Delete chat** to remove a conversation and its saved images. Clearing the site's browser data also removes local usage records.

## Links

- [Privacy Policy](https://aimodeltester.com/privacy)
- [Terms of Use](https://aimodeltester.com/terms)
- [AI Model Tester](https://aimodeltester.com/)
