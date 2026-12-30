# WhatsApp AI chatbot for Node-RED

A Node-RED function that answers WhatsApp messages from an allowed list of numbers with a Llama model on OpenRouter.

**State: incomplete.** [`flows.json`](flows.json) holds only the first function node. The WhatsApp, HTTP request and reply nodes in the picture are not in it, so you have to add and wire them yourself.

<p align="center"><img src="assets/image.png" width="820" alt="Node-RED editor showing WhatsApp input, a filter function, an OpenRouter request, a reply function and WhatsApp output"></p>
<sub>The full flow as it looked in the editor. The WhatsApp nodes show "Connecting".</sub>

## What the function does

- Drops messages from numbers that are not in `allowedNumbers`.
- Takes the text from the incoming message.
- Builds a request for `meta-llama/llama-3.3-8b-instruct:free` with a short system prompt.

## Use it

Import `flows.json`, put your number in `allowedNumbers`, and replace `YOUR_API_KEY_HERE` with your OpenRouter key.

I ran the function in Node with made-up messages: an allowed number produced a request and another number was dropped. Nothing was sent to WhatsApp or OpenRouter, and I did not check that the model is still offered.

## Licence

[MIT](LICENSE)
