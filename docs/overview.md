---
title: "API Platform AI Gateway Overview"
description: "Manage and secure AI traffic with API Platform AI Gateway: LLM providers, LLM proxies, MCP proxies, A2A agents, and guardrails for AI traffic."
mdx:
  format: md
---

# API Platform AI Gateway

A gateway for managing and securing AI traffic, including Large Language Model (LLM) APIs, Model Context Protocol (MCP) servers, and Agent2Agent (A2A) agents.

## Why use the AI Gateway

Run the AI Gateway when AI traffic needs the controls you already apply to your APIs. With it, you can:

- Apply guardrails that validate, filter, or transform content before it reaches a model or a client. See [Guardrails](guardrails/index.md).
- Serve one OpenAI-compatible endpoint that routes requests to multiple LLM providers. See [Multi-provider routing](routing/multi-provider-routing.md).
- Expose MCP servers through a central gateway, and apply authentication and access control to MCP traffic. See [MCP proxy](gateway-artifacts/mcp-proxy.md).
- Give an A2A agent one governed address, serve its Agent Card from the gateway, and apply policies to individual A2A operations. See [Agent governance](agent-governance/index.md).
- Collect logs, traces, and analytics for the traffic the gateway handles. See [Gateway logs](logging-and-tracing/gateway-logs.md).
- Run the gateway on its own, or register it with Agent Control Plane to govern the gateways across your organization. See [Connect to Agent Control Plane](setup-and-deployment/production-deployment/control-plane-connection.md).

## Who it is for

Two roles share the gateway. A platform administrator configures LLM providers, the credentials they use, and the policies that apply organization-wide. An AI developer creates LLM proxies on top of those providers, and adds the policies a single application needs.

## Deployment options

You can run the AI Gateway in two ways:

- **Standalone:** You configure LLM providers, LLM proxies, and MCP proxies through YAML files or the gateway's REST API. The gateway doesn't need a control plane.
- **Connected to Agent Control Plane:** The gateway still runs in your infrastructure, and you manage its artifacts from Agent Control Plane. Agent Control Plane runs either in API Platform Cloud or on your infrastructure. To connect to Agent Control Plane in API Platform Cloud, follow the [AI Gateway LLM quick start guide in API Platform Cloud](https://wso2.com/api-platform/docs/cloud/ai-gateway/llm/quick-start-guide/). For a self-hosted Agent Control Plane, see [Connect to Agent Control Plane](setup-and-deployment/production-deployment/control-plane-connection.md).

## Where to go next

- To install the gateway and route a first request through it, see the [quick start guide](quick-start-guide.mdx).
- To learn which artifacts a request passes through, see [How it works](how-it-works.md).
- To expose an MCP server through the gateway, see [MCP proxy](gateway-artifacts/mcp-proxy.md).
- To put an A2A agent behind the gateway, see [Agent governance](agent-governance/index.md).
