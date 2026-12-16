---
title: Local model endpoints
nav_order: 5
permalink: /model-server/
---

# Connect a local model

Use [local OCR](inbox.md) and offline assistant checks without starting a model. For optional model planning or extraction, start an independent OpenAI-compatible provider on this computer. Existing working providers can keep their current URL and model ID. No migration or deletion of model files is required.

## Desktop

1. Start the provider and load the model. Choose a vision model for images.
2. Open Settings and enter the provider’s base URL, including the API version. For example, use `http://127.0.0.1:8080/v1` if it listens on port 8080. Replace the default model ID with the exact ID your provider reports.
3. Clear any unused credential variable or enter the name of an environment variable containing the provider key. Never paste the key itself into the URL.
4. Save settings before testing. The connection check queries `GET /models` under the base URL. It does not test image support.
5. Select the model planner in Assistant for a trial task. Use synthetic inputs first. Start and stop the model in your provider.

## CLI

Replace the port and MODEL_ID before running this example for an unauthenticated local service.

```sh
fatrocu-cli settings set --protocol open-ai-compatible --endpoint http://127.0.0.1:8080/v1 --model MODEL_ID --api-key-env ""
fatrocu-cli connection-check
```

The client appends `/chat/completions` for inference. For local requests use a numeric loopback address. Other hosts, including the name localhost, trigger external transfer restrictions. Do not use a network endpoint with client data without permission.

[Endpoint implementation](https://github.com/Fatrocu/fatrocu-cli/blob/3.1.0/src/inference.rs) · [CLI settings](https://github.com/Fatrocu/fatrocu-cli/blob/3.1.0/src/main.rs)
