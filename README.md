# PayFlow Option 2: Low-cost real lab

Participants use a browser only. **Trainer** provisions Docker Compose on one isolated VM (or separate VM per team). This is a **real HTTP API**, PostgreSQL, Prometheus and Grafana, unlike Option 1's synthetic reports. It is **not** production-ready and should not be publicly exposed without access controls.

## Trainer setup
1. Provision a Linux VM with Docker Engine and Compose plugin installed by trainer/IT; start with 2 vCPU, 4–8 GB RAM for a small demonstration and size/test for actual team load. Restrict network to VPN or training users; use HTTPS reverse proxy with authentication for browser access. Do not expose ports 3000, 8000 or 9090 directly to the public Internet.
2. Copy repository to VM. `cp .env.example .env`; replace passwords with unique secrets. Keep `.env` out of Git.
3. `docker compose up -d --build` and `docker compose ps`.
4. Verify `curl http://localhost:8000/health/ready`, API docs at `/docs`, Grafana on port 3000 and Prometheus target UP.
5. In Grafana, create panels: `sum(rate(payflow_requests_total[1m])) by (status)` and `rate(payflow_payment_duration_seconds_sum[1m]) / rate(payflow_payment_duration_seconds_count[1m])` (allow data to accumulate). Alerting requires separate trainer configuration.
6. For participant access, publish only authenticated HTTPS links for `/docs` and Grafana, ideally separate isolated environments or tenant paths per team.
7. For a trainer-driven fault, change `FAULT_MODE=fail` or `slow` in `.env`, run `docker compose up -d --force-recreate api`, then reset to `normal`. For database incident use `docker compose stop db`, then `docker compose start db`; validate recovery.
8. GitHub Actions validates tests and builds an image. **Deployment to the VM is trainer-controlled, not automatically configured in this starter.** Trainer pulls approved changes and runs `docker compose up -d --build` at scheduled exercise checkpoints.

## Participant tasks (browser only)
- GitHub web UI: branch, edit API validation, add tests, PR and review CI checks.
- Open trainer-provided Swagger `/docs` and send a synthetic POST `/payments` request.
- Open Grafana dashboards; investigate real request/error/latency signals during trainer-injected failure.
- Write incident timeline, rollback recommendation, recovery verification and improvement backlog.

## Safety
No real payments. Do not use production credentials or public-facing endpoints. Training fault modes are intentional. Keep each team isolated. Backup/reset the lab before class. This is a teaching scaffold, not an enterprise deployment reference architecture.
