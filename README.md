# homelab

Documentation for the homelab that hosts my projects, work, and experiments: its hardware, services, network, and day-to-day operation.

> **Status:** Early stage. The homelab documentation is being rebuilt from scratch, and sections will be published as they are completed. See the [roadmap](#roadmap).

## Contents

- [About](#about)
- [Scope](#scope)
- [Principles](#principles)
- [Roadmap](#roadmap)
- [Security](#security)
- [Conventions](#conventions)

## About

The homelab is a place to run real workloads, test ideas before relying on them elsewhere, and practice operating systems over the long term. This repository records how it is built and how it is run, so that it can be understood, maintained, and rebuilt from its documentation.

## Scope

| Area | What it will cover |
|---|---|
| Hardware | The role of each class of machine, and the reasons behind the choices |
| Services | What runs in the homelab, and what each service is for |
| Network | The general layout and how traffic is separated |
| Operations | Runbooks for routine maintenance, backup, and recovery |

## Principles

These are the goals that guide the rebuild:

- **Reproducible:** prefer configuration in version control over manual changes.
- **Documented:** record the reason for a decision along with the decision.
- **Recoverable:** treat a backup as complete only after a restore has been tested.
- **Simple:** add a component only when it solves a real problem.

## Roadmap

- [ ] Hardware overview
- [ ] Services inventory
- [ ] Network layout
- [ ] Operating notes and runbooks

## Security

This is a public repository, so systems are described in general terms. Hostnames, IP addresses, credentials, and other identifying details are intentionally left out.

## Conventions

Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/), for example `docs(network): add layout overview`.
