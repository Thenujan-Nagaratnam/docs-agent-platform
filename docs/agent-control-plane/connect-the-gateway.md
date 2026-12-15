---
title: "Connect the gateway to Agent Control Plane"
description: "Find the page that connects your AI Gateway to Agent Control Plane, whether you're trying the control plane locally or registering a production gateway."
mdx:
  format: md
---

# Connect the gateway to Agent Control Plane

:::note[Requires Agent Control Plane]
A gateway can register only with a running Agent Control Plane deployment. For what registering gains you, see [Extend your gateway with Agent Control Plane](extend-your-gateway-with-agent-control-plane.md).
:::

Connecting a gateway takes two steps, in this order. First you add the gateway in Agent Control Plane, which issues a registration token for it. Then you give that token and the address of Agent Control Plane to the gateway runtime, which registers itself and stays connected.

## Choose your path

Four pages cover those two steps, each for a different situation. Find the row that matches yours:

| Situation | Page | What it covers |
|---|---|---|
| You want to try Agent Control Plane on your own machine first | [Get started with Agent Control Plane](https://wso2.com/agent-platform/docs/agent-control-plane/1.0.0/getting-started/) | Running the control plane locally, then creating a gateway in it |
| You're connecting a gateway on either runtime | [Connect AI gateways in production](https://wso2.com/agent-platform/docs/agent-control-plane/1.0.0/production/connect-gateways/) | The authoritative procedure for both Docker Compose and Kubernetes, including certificate trust |
| You need the console side — the gateway record and its token | [Set up an AI Gateway](https://wso2.com/agent-platform/docs/agent-control-plane/1.0.0/ai-gateways/setting-up/) | Adding a gateway in Agent Control Plane and obtaining its registration token |
| You're connecting a production Kubernetes gateway | [Connect to Agent Control Plane](../setup-and-deployment/production-deployment/control-plane-connection.md) | The gateway-side chart values and token storage |

## Verify the connection

Each path ends with its own check that the gateway registered. For a production connection, see [Verify](https://wso2.com/agent-platform/docs/agent-control-plane/1.0.0/production/connect-gateways/#verify). For a Helm installation, see [Step 3: Verify the connection](../setup-and-deployment/production-deployment/control-plane-connection.md#step-3-verify-the-connection).
