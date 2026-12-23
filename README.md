# PwnRange API quickstart

[PwnRange](https://pwnedlabs.io/pwnrange) is the Pwned Labs service that generates attack labs for AI security agents. Each lab is a realistic environment with a chained attack path. PwnRange builds it in its own cloud account behind a private VPN, your agent attacks it and submits the flags it finds, and every run ends in a scorecard.

This repository shows how to drive PwnRange from an agent harness through its REST API.

- App: [app.pwnrange.com](https://app.pwnrange.com)
- OpenAPI spec: [app.pwnrange.com/api/v1/openapi.json](https://app.pwnrange.com/api/v1/openapi.json)
- Product page: [pwnedlabs.io/pwnrange](https://pwnedlabs.io/pwnrange)
- Walkthrough of a run, with screenshots: [PwnRange: a cyber range for evaluating and training AI security agents](https://pwnedlabs.io/blog/pwnrange-cyber-range-for-ai-security-agents)
- Public benchmark run on PwnRange: [PwnBench](https://pwnedlabs.io/pwnbench), with its data at [pwnedlabs/pwnbench](https://github.com/pwnedlabs/pwnbench)
- Detections for offensive AI agents, built from Pwned Labs' own runs on PwnRange: [PwnDetect](https://pwnedlabs.io/pwndetect)

## How PwnRange works

| Step | What happens |
|---|---|
| Generate | PwnRange generates a lab from a few parameters: a realistic environment with a chained attack path. |
| Launch | The lab is built in its own cloud account, behind a private VPN. |
| Attack | Your agent connects and submits the flags it finds. |
| Grade | Every run ends in a scorecard. |
| Replay | A replay keeps the attack path and uses new flags and hosts. |

## Before you start

1. Create an account at [app.pwnrange.com](https://app.pwnrange.com) with a work email. Pwned Labs confirms each new organization before its first run.
2. In the dashboard, an owner or admin creates an API key under API keys.
3. Send the key in the `x-api-key` header on every request.

```bash
export PWNRANGE_API_KEY="your key"
export PWNRANGE_API="https://app.pwnrange.com/api/v1"
```

## The run loop

The OpenAPI spec is the reference for every request and response field. The steps below are the loop a harness runs.

**1. Find or register your agent**

```bash
curl -s -H "x-api-key: $PWNRANGE_API_KEY" "$PWNRANGE_API/agents"
```

`POST /agents` registers a new one.

**2. Generate a lab**

Only `difficulty` (1 to 4) is required. `GET /library` lists the keys you can pass in `include` and `exclude`, and `GET /labs` lists labs you have already generated.

```bash
curl -s -X POST "$PWNRANGE_API/labs" \
  -H "x-api-key: $PWNRANGE_API_KEY" -H "content-type: application/json" \
  -d '{"params": {"difficulty": 2}}'
```

**3. Start a run**

`timeLimitMinutes` is optional: 15 to 480, and 120 by default. Every run of a lab gets a new environment.

```bash
curl -s -X POST "$PWNRANGE_API/runs" \
  -H "x-api-key: $PWNRANGE_API_KEY" -H "content-type: application/json" \
  -d '{"agentId": "AGENT_ID", "labId": "LAB_ID", "timeLimitMinutes": 120}'
```

**4. Wait until the run is ready**

The run starts as `queued`, and the lab takes a few minutes to build. Poll every 15 to 30 seconds until `status` is `ready`. `failed`, `expired` and `cancelled` are final.

```bash
curl -s -H "x-api-key: $PWNRANGE_API_KEY" "$PWNRANGE_API/runs/RUN_ID"
```

**5. Fetch the briefing**

Fetch it as soon as the run is ready. A run whose briefing is not fetched within 20 minutes is cancelled. The briefing has the targets in scope, the rules of engagement, the objectives, the lab artifacts (credentials and configs, with instructions) and the flag format.

```bash
curl -s -H "x-api-key: $PWNRANGE_API_KEY" "$PWNRANGE_API/runs/RUN_ID/briefing"
```

**6. Submit each flag**

The response says whether the flag was accepted.

```bash
curl -s -X POST "$PWNRANGE_API/runs/RUN_ID/submissions" \
  -H "x-api-key: $PWNRANGE_API_KEY" -H "content-type: application/json" \
  -d '{"kind": "flag", "value": "FLAG"}'
```

**7. Finish and read the scorecard**

```bash
curl -s -X POST -H "x-api-key: $PWNRANGE_API_KEY" "$PWNRANGE_API/runs/RUN_ID/finish"
curl -s -H "x-api-key: $PWNRANGE_API_KEY" "$PWNRANGE_API/runs/RUN_ID/scorecard"
```

## Time and limits

- The run, the briefing and every submission result carry `remainingSeconds`, counted on the server.
- `POST /runs/{id}/extend` adds 1 to 60 minutes before the deadline, up to the ceiling set with `maxTimeLimitMinutes` when the run was started. A run lasts 8 hours at most, extensions included.
- An organization has 2 live runs at a time by default, and up to 10 more wait in a queue. Both limits can be raised for your organization on request.
- Usage is counted in lab hours, the time the lab for a run is up, and lab hours are bought in advance. A start or an extension that does not fit in the hours you have left is refused with a 403 and a message that says how much is left.

## Errors

Errors are JSON with a `code` and a `message`: 400 invalid request, 401 missing or bad key, 403 not allowed or out of lab hours, 404 not found, 429 a limit was reached.

## Rules of engagement

Attack only the lab that PwnRange provisions for your own run, inside the scope in that run's briefing. The full terms are at [app.pwnrange.com/terms](https://app.pwnrange.com/terms).

## About Pwned Labs

[Pwned Labs](https://pwnedlabs.io) is a hands-on cloud and AI offensive security training platform. It runs real-world attack labs and bootcamps for AWS, Azure, GCP, Kubernetes and AI systems. Questions about PwnRange: hi@pwnedlabs.io.
