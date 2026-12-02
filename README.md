# HY4 Anthropic SDK Starter

Use Tencent HY4 through CometAPI with the Anthropic Python or TypeScript SDK.

This starter covers basic messages, system prompts, streaming, timeouts, and error handling using an Anthropic-compatible endpoint.

> **Compatibility notice:** Provider compatibility is not always identical to Anthropic’s first-party API. Confirm the current CometAPI base URL, model ID, supported content types, and request fields before production use.

## Features

- Python and TypeScript examples
- Basic Messages API requests
- System instructions
- Streaming responses
- Configurable model ID and base URL
- Timeouts and bounded retries
- Basic error handling

## Setup

### Python

```bash
python -m pip install --upgrade anthropic
```

### TypeScript

```bash
npm install @anthropic-ai/sdk
npm install --save-dev tsx typescript @types/node
```

Set your CometAPI credentials:

```bash
export COMETAPI_KEY="your_api_key_here"
export HY4_MODEL="hy4"
export COMETAPI_ANTHROPIC_BASE_URL="https://api.cometapi.com"
```

Never commit API keys or `.env` files containing secrets.

## Python

Create `examples/messages.py`:

```python
import os

from anthropic import (
    APIConnectionError,
    APIStatusError,
    APITimeoutError,
    Anthropic,
    RateLimitError,
)

api_key = os.environ.get("COMETAPI_KEY")
if not api_key:
    raise SystemExit("Set COMETAPI_KEY before running this example.")

model = os.environ.get("HY4_MODEL", "hy4")
base_url = os.environ.get(
    "COMETAPI_ANTHROPIC_BASE_URL",
    "https://api.cometapi.com",
)

client = Anthropic(
    api_key=api_key,
    base_url=base_url,
    timeout=120.0,
    max_retries=2,
)


def print_text(message):
    for block in message.content:
        if getattr(block, "type", None) == "text":
            print(block.text)


def basic_message():
    message = client.messages.create(
        model=model,
        max_tokens=1024,
        system=(
            "You are a concise senior software engineer. "
            "State uncertainty explicitly."
        ),
        messages=[
            {
                "role": "user",
                "content": "What does idempotent mean for an API?",
            }
        ],
    )

    print_text(message)
    print(f"\nUsage: {message.usage}")


def streaming_message():
    with client.messages.stream(
        model=model,
        max_tokens=256,
        messages=[
            {
                "role": "user",
                "content": "Explain REST in three short bullets.",
            }
        ],
    ) as stream:
        for text in stream.text_stream:
            print(text, end="", flush=True)

    print()


def main():
    try:
        print("Basic message\n")
        basic_message()

        print("\nStreaming message\n")
        streaming_message()

    except APITimeoutError as exc:
        raise SystemExit("The CometAPI request timed out.") from exc
    except RateLimitError as exc:
        raise SystemExit(
            "CometAPI rate-limited the request. Try again later."
        ) from exc
    except APIConnectionError as exc:
        raise SystemExit(
            "Could not connect to the configured CometAPI endpoint."
        ) from exc
    except APIStatusError as exc:
        request_id = getattr(exc, "request_id", None)
        suffix = f" Request ID: {request_id}" if request_id else ""
        raise SystemExit(
            f"CometAPI returned HTTP {exc.status_code}.{suffix}"
        ) from exc


if __name__ == "__main__":
    main()
```

Run it:

```bash
python examples/messages.py
```

## TypeScript

Create `examples/messages.ts`:

```typescript
import Anthropic from "@anthropic-ai/sdk";

const apiKey = process.env.COMETAPI_KEY;

if (!apiKey) {
  throw new Error("Set COMETAPI_KEY before running this example.");
}

const model = process.env.HY4_MODEL ?? "hy4";
const baseURL =
  process.env.COMETAPI_ANTHROPIC_BASE_URL ??
  "https://api.cometapi.com";

const client = new Anthropic({
  apiKey,
  baseURL,
  timeout: 120_000,
  maxRetries: 2,
});

async function basicMessage(): Promise<void> {
  const message = await client.messages.create({
    model,
    max_tokens: 1024,
    system:
      "You are a concise senior software engineer. " +
      "State uncertainty explicitly.",
    messages: [
      {
        role: "user",
        content:
          "Review the implications of renaming userId to user_id " +
          "across an API. Do not invent project details.",
      },
    ],
  });

  for (const block of message.content) {
    if (block.type === "text") {
      console.log(block.text);
    }
  }

  console.log("\nUsage:", message.usage);
}

async function streamingMessage(): Promise<void> {
  const stream = client.messages.stream({
    model,
    max_tokens: 256,
    messages: [
      {
        role: "user",
        content: "Explain REST in three short bullets.",
      },
    ],
  });

  stream.on("text", (text) => {
    process.stdout.write(text);
  });

  await stream.finalMessage();
  process.stdout.write("\n");
}

async function main(): Promise<void> {
  try {
    console.log("Basic message\n");
    await basicMessage();

    console.log("\nStreaming message\n");
    await streamingMessage();
  } catch (error) {
    if (error instanceof Anthropic.APIError) {
      console.error(
        `CometAPI request failed with status ${error.status ?? "unknown"}.`,
      );
    } else {
      console.error(error);
    }

    process.exitCode = 1;
  }
}

void main();
```

Run it:

```bash
npx tsx examples/messages.ts
```

## Project Structure

```text
hy4-anthropic-sdk-starter/
├── examples/
│   ├── messages.py
│   └── messages.ts
├── .gitignore
├── LICENSE
├── README.md
└── package.json
```

Suggested `.gitignore`:

```gitignore
.env
.venv/
__pycache__/
node_modules/
dist/
```

## Compatibility Notes

Before using this starter, confirm that CometAPI currently supports:

- The `hy4` model identifier
- Its Anthropic-compatible Messages API
- The configured base URL
- System instructions
- Streaming
- Usage reporting
- Your required context and output limits
- Current pricing and rate limits

`max_tokens` is required by the Messages API, so set it deliberately to control response length and cost.

Do not assume that every Anthropic SDK feature is supported by a compatible provider. Test tool use, structured content, streaming events, error formats, and multi-turn behavior separately if your application depends on them.

HY4 is described as a text model, but confirm the deployment’s supported content types before sending image, audio, PDF, or other multimodal blocks.

## OpenAI-Compatible Alternative

If you prefer the OpenAI SDK, CometAPI may also expose HY4 through an OpenAI-compatible endpoint. The base URL and request format are different, so keep provider configuration outside your application logic.

Confirm the current OpenAI-compatible endpoint in the CometAPI documentation before use.

## Privacy and Security

Prompts and responses are sent to CometAPI. Before sending sensitive information:

- Confirm that you are authorized to share it.
- Review CometAPI’s current privacy and retention terms.
- Remove secrets and unnecessary personal information.
- Avoid logging confidential prompts or complete responses.
- Use narrowly scoped API keys where available.
- Rotate any key that is accidentally exposed.

## Pricing

Pricing can change, so this starter does not hard-code token rates. Check the current CometAPI model listing and measure actual usage before estimating production costs.

## Links

- [HY4 on CometAPI](https://www.cometapi.com/models/hunyuan/hy-4/?utm_source=google&utm_medium=github&utm_campaign=bom)
- [CometAPI documentation](https://apidoc.cometapi.com)

## License

MIT. Add a `LICENSE` file containing the MIT License before publishing.

*Disclosure: I’m affiliated with CometAPI. The model-page link contains campaign-tracking parameters.*
