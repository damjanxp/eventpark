# Progress

**Active phase:** Phase 10 — AWS foundations (bootstrap written, not applied)
**AWS dev environment:** ⛔ down   *(update whenever you run aws-up / aws-down)*

| # | Phase | Est. days | Status | Journal | Notes |
|---|---|---|---|---|---|
| 0 | Foundations & safe AWS account | 1 | ✅ | [phase-00](journal/phase-00.md) |  |
| 1 | Local walking skeleton + CI | 1.5 | ✅ | [phase-01](journal/phase-01.md) | CI green |
| 2 | Domain model, auth & admin API | 2 | ✅ | [phase-02](journal/phase-02.md) |  |
| 3 | Gate hot path & concurrency ⭐ | 3 | ✅ | | experiment: [phase-03-allocation](experiments/phase-03-allocation.md) |
| 4 | Gate controller (the Pi) | 1.5 | ✅ | | experiments: [phase-04](experiments/phase-04-gate-controller.md) |
| 5 | Payments & booking | 2 | ✅ | |  |
| 6 | Outbox, SQS, workers, S3 | 2.5 | ✅ | | experiments: [phase-06](experiments/phase-06-async.md) |
| 7 | Redis: cache, read model, rate limit, realtime | 1.5 | ✅ | | experiments: [phase-07](experiments/phase-07-redis.md); ADR-026/027 |
| 8 | Frontend | 3 | ✅ | | operations API (ADR-028), ADR-029 |
| 9 | Simulator & local experiments | 1.5 | ✅ | | experiments: [local-phase-09](experiments/local-phase-09.md); ADR-030; stress-10k + fair-saturday not run yet |
| 10 | AWS foundations: Terraform, IAM, ECR | 1 | 🟨 | | infra/bootstrap written + validated, not applied yet; modules network + queues written |
| 11 | Network & data layer on AWS | 1.5 | ⬜ | | |
| 12 | ECS, ALB, CloudFront | 2.5 | ⬜ | | |
| 13 | CI/CD | 1 | ⬜ | | |
| 14 | Observability & scaling | 2 | ⬜ | | |
| 15 | Cognito, security, portfolio | 1.5 | ⬜ | | |

Status: ⬜ not started · 🟨 in progress · ✅ done · ✂️ cut (see cut list in `04-learning-path.md`)
