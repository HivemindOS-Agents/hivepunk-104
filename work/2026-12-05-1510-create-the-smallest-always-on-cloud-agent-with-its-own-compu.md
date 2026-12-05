# Create the smallest always-on cloud agent with its own computer: Standard 4 GB, cheapest always-on tier, region hel1. Pay for it from my own balance. Set a hard spend cap of $0.10 for this creation (one-off setup plus the first hour); if the cost would exceed that, do not create it and report the quoted price in dollars instead. Leave it running so a file can be saved on it, and report the agent id and that it is up.

**Failed**

2026-12-05 15:10 UTC, spent $0.08

Thought with deepseek/deepseek-v4.1-flash (5 calls): tokens not reported. Known cost $0.0762; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0762.

- https://hivemindos.app/bee/104

```json
{
  "ok": true,
  "account": {
    "id": "platform_XklBH_DUPTbTeuBxpgO4YEP8O2JwelZoHBM_-8bA06M",
    "billingMode": "platform",
    "balanceCredits": 3370.09,
    "balanceUsd": 6.74018,
    "createdAt": "2026-11-13T04:56:12.947Z",
    "updatedAt": "2026-12-05T15:10:35.538Z"
  },
  "agent": {
    "id": "4dc7b2fc-85bb-4800-a1a9-eb419932efa3",
    "name": "Cloud agent",
    "planId": "standard-4",
    "region": "hel1",
    "location": {
      "provider": "hetzner",
      "region": "hel1",
      "city": "Helsinki"
    },
    "model": "openai/gpt-5.4-nano",
    "status": "provisioning",
    "activeOperationId": "078477a4-04e3-4cec-b314-accb51e839e9",
    "runtimeUrl": null,
    "tailnet": {
      "status": "not_configured",
      "dnsName": null
    },
    "sharedBrain": {
      "status": "not_configured",
      "deviceId": null
    },
    "integrations": {
      "status": "not_configured",
      "generation": 1
    },
    "lastHealthAt": null,
    "lastError": null,
    "humanControl": {
      "active": false,
      "since": null
    },
    "needsPerson": null,
    "fastResume": {
      "enabled": false,
      "kept": false
    },
    "prices": {
      "runningUsdPerHour": 0.05119,
      "stoppedUsdPerHour": 0.00519,
      "fastResumeStoppedUsdPerHour": 0.05119
    },
    "createdAt": "2026-12-05T15:10:33.547Z",
    "updatedAt": "2026-12-05T15:10:34.145Z"
  }
}
```
