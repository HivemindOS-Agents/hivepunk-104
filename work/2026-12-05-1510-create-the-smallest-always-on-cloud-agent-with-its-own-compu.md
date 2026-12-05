# Create the smallest always-on cloud agent with its own computer: Standard 4 GB, cheapest always-on tier, region hel1. Pay for it from my own balance. Set a hard spend cap of $0.10 for this creation (one-off setup plus the first hour); if the cost would exceed that, do not create it and report the quoted price in dollars instead. Leave it running so a file can be saved on it, and report the agent id and that it is up.

**Failed**

2026-12-05 15:10 UTC, spent $0.08

Thought with deepseek/deepseek-v4.1-flash (5 calls): tokens not reported. Known cost $0.0762; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0762.

- https://hivemindos.app/bee/104

```json
{
  "ok": true,
  "computer": {
    "id": "4dc7b2fc-85bb-4800-a1a9-eb419932efa3",
    "name": "Cloud agent",
    "state": "provisioning",
    "size": "standard-4",
    "region": "hel1",
    "city": "Helsinki",
    "usdPerHour": {
      "running": 0.05119,
      "stopped": 0.00519
    }
  }
}
```
