# Gemini CLI Context: Twitter Bot

This project is an automated Twitter bot that leverages Google's Gemini AI for content generation and posts to Twitter (X) using the Twitter API v2. It is built with TypeScript and designed to run with the Bun runtime, primarily automated via GitHub Actions.

## Project Overview

- **Purpose**: Automates Twitter content creation and posting using AI.
- **Main Technologies**:
    - **Runtime**: [Bun](https://bun.sh/) (native TypeScript support, high performance).
    - **AI Engine**: [Google Gemini AI](https://ai.google.dev/) (`@google/genai`).
    - **API Client**: [Twitter API v2](https://github.com/PLhery/node-twitter-api-v2).
    - **Automation**: GitHub Actions (scheduled runs).

### Architecture

The codebase follows a modular, class-based structure:
- `src/classes/AutoTwitterBot.ts`: Orchestrates the generation and posting process.
- `src/classes/GeminiContentGenerator.ts`: Manages AI prompts and interacts with the Gemini API.
- `src/classes/TwitterBot.ts`: Wrapper for the Twitter API client.
- `src/functions/bot.ts`: The main entry point for both continuous and one-time execution.
- `src/utils/config.ts`: Centralizes configuration from environment variables.

## Building and Running

### Prerequisites
- [Bun](https://bun.sh/) installed locally for development.
- API keys for Gemini and Twitter.

### Key Commands
- `bun install`: Install dependencies.
- `bun run post`: Executes a single generation and post (sets `RUN_ONCE=true`).
- `bun run src/functions/bot.ts`: Runs the bot. If `RUN_ONCE` is not set, it runs continuously on an interval.
- `bun run post1`: Runs a test script (`src/functions/test.ts`) for Gemini content streaming.

## Configuration (Environment Variables)

The bot requires several environment variables to function correctly. **Note: There is a discrepancy between the codebase and the documentation regarding variable names.**

### Required Variables (per `src/classes/TwitterBot.ts` and `src/classes/AutoTwitterBot.ts`)
- `GEMINI_API_KEY`: API Key for Google Gemini.
- `TWITTER_CONSUMER_API_KEY`: Twitter App API Key.
- `TWITTER_CONSUMER_API_SECRET`: Twitter App API Secret.
- `TWITTER_OAUTH_ACCESS_TOKEN`: Twitter Account Access Token.
- `TWITTER_OAUTH_ACCESS_TOKEN_SECRET`: Twitter Account Access Token Secret.

### Optional Variables
- `CONTENT_TYPE`: `random`, `trending`, or `mixed` (default: `mixed`).
- `POST_INTERVAL`: Interval in milliseconds for continuous mode (default: `3600000` / 1 hour).
- `GEMINI_MODEL_NAME`: The Gemini model to use (default: `gemini-2.0-flash`).
- `RUN_ONCE`: If set to `"true"`, the bot posts once and exits.

> [!WARNING]
> **Naming Discrepancy**: The GitHub Action workflow (`post-tweet.yml`) and `README.md` use different names for Twitter secrets (e.g., `TWITTER_API_KEY` instead of `TWITTER_CONSUMER_API_KEY`). Ensure these are aligned when deploying.

## Development Conventions

- **Modularity**: Logic is encapsulated within classes in `src/classes/`.
- **Environment Driven**: All configuration and secrets are passed via environment variables.
- **TypeScript First**: The project uses TypeScript natively with Bun, avoiding a separate compilation step.
- **Error Handling**: Basic try-catch blocks are used in API wrappers to prevent crashes during automated runs.
- **Logging**: Console logs are used for monitoring execution progress and content generation.
