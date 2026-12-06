# API Examples

Examples for authenticating, registering agents, routing through the gateway, querying usage, and managing policies.

## Authentication & Registration

```bash
# Register a new agent
curl -X POST https://api.agentvoir.example/v1/agents \
  -H "Content-Type: application/json" \
  -d '{"name": "support-bot", "owner": "team-ops"}'

# Authenticate with API key
curl https://api.agentvoir.example/v1/auth/whoami \
  -H "Authorization: Bearer $AGENT_VOIR_API_KEY"
```

## Gateway

```bash
# Route a model request through the gateway
curl -X POST https://api.agentvoir.example/v1/gateway/chat/completions \
  -H "Authorization: Bearer $AGENT_VOIR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "gpt-4o-mini", "messages": [{"role": "user", "content": "Hello"}]}'
```

## Usage

```bash
# Fetch usage summary for an agent
curl "https://api.agentvoir.example/v1/usage?agent_id=support-bot&window=7d" \
  -H "Authorization: Bearer $AGENT_VOIR_API_KEY"
```

## Policy

```bash
# Create or update a rate-limit policy
curl -X PUT https://api.agentvoir.example/v1/policies/default \
  -H "Authorization: Bearer $AGENT_VOIR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"max_requests_per_minute": 60, "max_tokens_per_day": 100000}'
```

## SDK Snippets

See the repository `sdk/` directory for typed Go and TypeScript client examples.
