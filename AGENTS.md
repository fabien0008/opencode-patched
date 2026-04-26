# Repository Context for AI Agents

> This repository is a **patched fork** of the official OpenCode repository.

## Critical Information
- **Main Change**: DeepSeek `reasoning_content` Fix.
- **Problem Solved**: Error 400 when using DeepSeek models in multi-turn conversations (OpenRouter and Direct API).
- **Files Modified**:
    - `packages/opencode/src/provider/transform.ts`: Added normalization logic to ensure reasoning blocks are always present and correctly extracted from metadata.
    - `packages/opencode/src/provider/provider.ts`: Injected `wrapLanguageModel` middleware to intercept and format DeepSeek-specific payloads right before the fetch call.

## Instruction for Future Maintenance
If you (the agent) are asked to update this repository or re-apply the patch to a newer version:
1.  Check `packages/opencode/src/provider/transform.ts` for the `deepseek` string to see if the normalization is still there.
2.  Check `packages/opencode/src/provider/provider.ts` for the `wrapLanguageModel` injection in the `resolveSDK` function.
3.  Do NOT perform a clean `git pull` from upstream without re-verifying these two points, as it will break the DeepSeek compatibility.

## Build Status
- Last successful build: April 26, 2026.
- Binaries are available in `packages/opencode/dist/`.
