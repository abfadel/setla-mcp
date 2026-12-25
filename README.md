# Setla Verification

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-abfadel-setla-mcp-cff1a36d/badge.svg)](https://www.tensorblock.co/mcp/servers/github-abfadel-setla-mcp-cff1a36d)

Use **Setla Verification** to find out how Setla checks work delivered by an AI agent. You can inspect input requirements, expected outputs and signed receipt formats without an account. Start with the public server below. It cannot run a check, read private jobs or move money.

This repository contains the connection settings and registry manifest for the hosted server. There is nothing to build or run locally.

## Connect without an API key

In a client that supports remote MCP, add a server named **Setla Verification**. Choose **Streamable HTTP**, leave authentication off and enter this URL.

```text
https://api.setla.ai/v1/mcp/discovery
```

For Claude Code, run this command.

```bash
claude mcp add --transport http setla-verification https://api.setla.ai/v1/mcp/discovery
```

For clients that use an `mcpServers` configuration, add this entry alongside any existing servers.

```json
{
    "mcpServers": {
        "setla-verification": {
            "type": "http",
            "url": "https://api.setla.ai/v1/mcp/discovery"
        }
    }
}
```

You can also find Setla Verification in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/ai.setla%2Fverification/versions/latest) and [Glama’s connector directory](https://glama.ai/mcp/connectors/ai.setla/verification).

## Try a question

> Use Setla Verification to explain what I need to supply for csv-to-json-v1. Would the delivery pass if the rows came back in a different order?

Your client should call `get_verification_capabilities` with an empty object. The template requires `csv` and `columns`. The result must match the expected row order, keys and values, so reordering distinct rows fails the check. You can ask this question without sending any customer data.

To inspect the same public response from a terminal, run this read-only request.

```bash
curl -fsS https://api.setla.ai/v1/mcp/discovery \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_verification_capabilities","arguments":{}}}'
```

Look for `result.structuredContent.data.templates` and `result.structuredContent.data.verification`. If the client prompts for a key, check that the URL ends in `/discovery`. The public server exposes just one tool and allows 60 requests per minute.

## Documentation and support

See [Setla’s MCP guide](https://setla.ai/docs/mcp) for the private job reader and full automation server. Both require separate authorization. The example in this repository connects only to public discovery.

For help, contact [Setla support](https://setla.ai/contact). Report security issues through [Setla’s security contact](https://setla.ai/.well-known/security.txt). Keep access keys, private job data and payment information out of public issues.
