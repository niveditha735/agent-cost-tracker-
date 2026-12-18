# Agent Cost Tracker

A small Python tool that records the token usage and cost of each AI model call an agent makes, prints a report, and stops the agent if it goes over a budget.

## Features
- Records model, step name, input tokens, output tokens and cost for every call
- Cost report broken down by model and by step
- Budget limit that raises an error when spending passes it
- Saves a full log to `cost_log.json`

## How to run
```
python cost_tracker.py
```
No packages needed, only Python 3.

## Example output
```
STOPPED: Budget exceeded: $0.014910 of $0.010000

=== Agent cost report ===
Calls: 4
Total cost: $0.014910

By model:
  example-large   $0.014600
  example-small   $0.000310

By step:
  final answer    $0.009800
  plan            $0.004800
  search          $0.000310
```

## Notes
- The prices in `PRICES` are example numbers. Replace them with your provider's real prices.
- The budget is checked after each call is recorded, so the call that crosses the limit has already happened.

## Planned
- Estimate cost before a call and block it if it would exceed the budget
- Read token counts from real API responses
- Chart of cost per step
