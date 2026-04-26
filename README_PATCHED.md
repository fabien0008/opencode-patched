# OpenCode Patched for DeepSeek

This repository contains a patched version of OpenCode v1.14.24, specifically modified to address the `reasoning_content` error (HTTP 400) when using DeepSeek models (V4 Flash, R1, etc.).

## Changes and Why

### The Issue
DeepSeek API (and some other thinking models) requires that if a previous assistant message contained "thinking" or "reasoning", that content MUST be passed back to the API in subsequent turns of the conversation. Failure to do so results in a `400 Bad Request` error: `The reasoning_content in the thinking mode must be passed back to the API.`

### The Fix
1.  **Message Normalization (`packages/opencode/src/provider/transform.ts`)**: 
    - Ensures that all assistant messages sent to DeepSeek include a reasoning block (even if empty) to satisfy the API's structural requirements.
    - Added logic to correctly extract reasoning content from OpenRouter metadata if the primary content block is empty.

2.  **SDK Wrapping (`packages/opencode/src/provider/provider.ts`)**:
    - Implemented a middleware layer using `wrapLanguageModel` from the AI SDK.
    - This middleware intercepts the parameters right before they are sent to the provider and ensures that any `reasoning` part in the `content` array is extracted and placed into the top-level `reasoning_content` field, as expected by DeepSeek-compatible APIs.

## How to Build

This project uses `bun` and `npm`.

1.  Install dependencies:
    ```bash
    npm install
    ```
2.  Build the project:
    ```bash
    npm run build
    ```

## Installation

Once built, you can use the generated binary or link the package:
```bash
npm link
```
Or point your `PATH` to `packages/opencode/bin/opencode`.

