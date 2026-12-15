# E.V.A.

**Entidade Virtual Adaptativa** is my project for a **local-first personal assistant** with a Java core. It is designed to bring together information from my daily routine, hardware resale business, and homelab.

**Current phase — MARK 0 · Foundation.** The first milestone is to run a minimal application in my homelab, with tests, continuous integration, and a Docker image.

## What E.V.A. is designed to do

The first usable release will focus on routine tracking: habits, workouts, goals, and check-ins. Later, I plan to integrate Lote a Lote and Proxmox so the assistant can combine information I currently look up in different places into one morning summary.

A future summary could show the day's study focus, a product that has been sitting in stock, and an alert about an overnight backup failure.

## How the proposed design works

Natural-language interpretation comes after the core is ready. The model proposes an action. The Java core validates the data, checks permissions, and requests confirmation when needed. It records decisions and outcomes for auditing. The design also includes direct commands and scheduled routines that work without the model.

This design is the basis of my Software Engineering capstone proposal. I want to evaluate whether separating interpretation from execution reduces unauthorized actions while keeping legitimate requests usable.

## Roadmap

| Phase | Planned deliverable |
| --- | --- |
| **MARK 0 · Foundation** | Minimal Spring Boot application, automated tests, a build and Docker image in GitHub Actions, and deployment to the homelab. |
| **MARK I · Routine** | Java API with authentication and PostgreSQL persistence for habits, workouts, goals, and check-ins. |
| **MARK II · Dashboard** | Responsive web interface for viewing and updating routines on a phone or computer. |
| **Later phases** | Integrations, automatic summaries, authorized and audited tools, and natural-language interaction. |

## History

The original E.V.A. was an inventory system I built to study Java and persistence. It is available in [eva-legado](https://github.com/Cassio06/eva-legado). The [inventory project's MARK II](https://github.com/Cassio06/eva-legado/tree/eva/mark-ii) has its own branch.

## License

[MIT](LICENSE)
