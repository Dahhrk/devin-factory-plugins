---
name: loop
description: Route recurring Devin Cloud work to Automations and until-done work to the built-in goal command instead of fake in-session sleep loops
argument-hint: "[interval] <prompt>"
---

# Loop

Devin does not support Cursor-style in-session `/loop`. Use the primitive that matches the actual request:

- **Until-done work**: use Devin's built-in `/goal <objective>`.
- **Recurring cloud work**: create or update a Devin Automation with a schedule trigger.
- **One immediate repetition**: run it now; do not create a loop.

Never arm a background `sleep` loop and call it durable cloud behavior. A cloud VM can sleep or be replaced, and a shell loop is not the scheduler.

## Parse

Accept `/cloud-commands:loop [interval] <prompt>`.

Examples of intervals: `30s`, `5m`, `2h`, `1d`, `every weekday at 9am`, or a cron-like phrase. If the prompt is empty, show:

```text
Usage: /cloud-commands:loop [interval] <prompt>
```

If there is no interval, treat the cadence as a material choice and ask before creating anything.

## Route

1. If the request is "keep doing X until condition Y", stop here and tell the user to use `/goal <objective>`; that is the correct Devin primitive.
2. If the request is recurring independent cloud work, continue with an automation.
3. If the request requires state inside this exact session, say that Devin Cloud does not expose a durable in-session timer primitive. Offer the closest automation or `/goal` route instead of pretending.

## Before creating an automation

Recurring cloud work starts future sessions and can spend money. Before creation, restate and get explicit approval for:

- prompt that each future session receives
- cadence in plain words
- RRULE or schedule representation when using the API
- target repositories, resources, tools, and run identity
- whether this is a new automation or an update to an existing one

The user's invocation alone is not approval for recurring spend.

## Create or update

Prefer the Automations page when the user is operating interactively and no API credential is already available. Use the v3 API only when `DEVIN_API_KEY` and the organization id are already configured with `ManageOrgAutomations` permission. Never invent, harvest, or print credentials.

API shape, when credentials are already present:

```bash
curl -X POST "https://api.devin.ai/v3/organizations/$DEVIN_ORG_ID/automations" \
  -H "Authorization: Bearer $DEVIN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Readable automation name",
    "run_as": {"type": "organization"},
    "triggers": [{
      "event_type": "schedule:recurring",
      "conditions": {"any": [{"all": [{
        "field": "rrule",
        "operator": "recurrence",
        "value": "FREQ=DAILY;BYHOUR=13;BYMINUTE=0"
      }]}]}
    }],
    "actions": [{
      "type": "start_session",
      "prompt": "Prompt each cloud session receives"
    }]
  }'
```

Convert local clock times explicitly. Devin evaluates RRULE schedules in UTC.

## Verify and report

After creation or update, read the automation back or inspect the Automations page and report:

- automation name or id
- enabled state
- cadence
- next run time when available
- exact prompt target

For stop requests, disable or delete the matching automation and verify that it no longer has a next run. If multiple automations match, ask which one instead of guessing.
