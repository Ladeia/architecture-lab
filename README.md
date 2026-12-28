# Architecture Lab

An independent laboratory for exploring software architecture through reproducible experiments and explicit engineering decisions.

## Purpose

The goal is to evaluate architectural approaches in context, rather than treat any pattern as a universal solution. Each experiment will document the problem, constraints, alternatives, implementation, and trade-offs.

## Roadmap

- [ ] Modular monolith: module boundaries and dependency rules
- [ ] Hexagonal architecture: ports, adapters, and testability
- [ ] Domain-driven design: bounded contexts and domain modeling
- [ ] Evolutionary architecture: fitness functions and architectural guardrails
- [ ] Architecture trade-offs: modular monolith versus distributed services

## Experiment format

Each experiment will include a README, an architecture diagram, relevant ADRs, automated tests, local execution instructions, and a discussion of limitations. Where meaningful, comparisons will use reproducible measurements.

## Planned technology stack

Kotlin, Spring Boot, Gradle, PostgreSQL, Docker, and Testcontainers. Tools will be selected according to each experiment's requirements.

## Status

Early-stage project. Experiments are planned, not yet implemented. All examples will be independent of employer systems and confidential information.

## Author

[Antonio Ladeia](https://antonioladeia.com/) · [Engineering Notes](https://github.com/Ladeia/engineering-notes)

## Repository guide

- [Roadmap](ROADMAP.md)
- [Contribution guidelines](CONTRIBUTING.md)
- [Agent instructions](AGENTS.md)
- [Experiment template](templates/experiment.md) and [architecture decision records](docs/adr/README.md)

Run `python3 scripts/check_docs.py` to validate the initial documentation baseline.
