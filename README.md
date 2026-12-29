# Event Parking Platform

Parking software for events: a lot of gates, a lot of cars, and a live view of how full everything is. The code uses the short name `eventpark`.

> Work in progress. Everything runs locally. The AWS part is still being written and nothing is deployed yet.

## Why I made it

I worked with real barriers, ticket printers and QR scanners at venues in Belgrade. I wanted to build the software behind them myself and learn AWS along the way.

## What works now

- **Entry and exit:** simulated gates ask the API on every scan. The last free spot is checked inside PostgreSQL, so two gates can't sell it at the same time.
- **Bad network:** if a gate doesn't get an answer it sends the same request again, and the driver isn't charged twice.
- **Booking:** drivers book online and get a QR code. Payments go through a fake payment service.
- **Live dashboard:** the numbers update over WebSockets while cars come in.
- **Traffic simulator:** sends thousands of cars, breaks things on purpose and then checks that all the numbers still add up.

## What I found with the simulator

| Problem | Result |
|---|---|
| 200 drivers press the ticket button for 10 free spots, naive version | 191 tickets printed |
| The same thing with the check inside PostgreSQL | exactly 10 tickets |
| 2,000 cars in 15 simulated minutes | all got in and out, the p95 for issuing a ticket was 84 ms |

It also caught an exit payment that was counted twice, and payments that got lost when the payment service answered before we saved the order. Both are fixed. Details are in [docs/experiments](docs/experiments).

## Stack

Python, FastAPI, PostgreSQL, Redis, SQS (local emulator), React, TypeScript, Docker, Terraform, GitHub Actions

## Run it

You need Docker, uv and make.

```bash
make up      # starts everything
make seed    # demo venue, users and events
make sim SCENARIO=rush-2000-in-15
make help    # all commands
```

## What's next

- [ ] Finish the Terraform modules
- [ ] Deploy to AWS
- [ ] Load test with 10,000 cars

## More

- [How it's built](docs/02-architecture.md)
- [Why I picked X over Y](docs/decisions.md)

I'm building this with Claude Code. How the gates behave comes from what I saw on the job.
