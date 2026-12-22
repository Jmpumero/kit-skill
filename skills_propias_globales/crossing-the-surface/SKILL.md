---
name: Crossing the Surface
description: Use when adding an HTTP route, socket, queue consumer, cron, CLI or migration, or before saying "verified" without crossing the surface. Triggers: new endpoint, consumer, worker, migration, config change, e2e omitted.
---

# Crossing the surface

A service tested from inside proves the brain, not the wiring. Every new surface gets one test
that crosses it end to end, in the same change that adds it.

**Cost decides scope, never existence.** The test is the simplest one that uses the real transport
and the real store; never simulate the surface.

## A surface is anything a client reaches

| Surface | Minimum proof |
|---|---|
| HTTP route | request with a real session -> status + row in the store |
| WebSocket | real connection with a real credential -> frame in, ack out, row stored |
| Queue consumer | publish a real message -> consumer writes the row |
| Cron / janitor | run one tick -> the effect is visible |
| Migration | apply it on a real database, from the host |
| Config / env | boot the service and read the log |
| Auth / permissions | two users: one allowed, one denied |
| Critical UI flow | browser walkthrough, with a screenshot as evidence |
| CLI / importer | invoke it -> exit code + output |
| Deploy | the artifact starts and answers its health check |
| Documentation | run the commands exactly as written |

## Does not count

- A domain or service test: it never touches the wire.
- Asserting the route exists.
- Mocking the transport or the database.
- A manual check as the only evidence.

## Rationalisations

| Excuse | Reality |
|---|---|
| "The service test covers it" | It covers the inside, never the wire. |
| "Mounting a server, queue or browser is expensive" | Shipping the bug costs more than the test. |
| "I will verify it by hand" | Manual checks do not stay; the next change breaks it silently. |
| "It is only a prefix / parsing / config" | That is exactly what the boundary test catches and the unit test cannot. |
| "The suite is green" | Green means the paths it touched are green. |
| "I will add the e2e after" | After is where it never happens. |

## Red flags — stop and start over

- Writing "verified" without having crossed the surface.
- A new route or consumer with only `domain/` or service tests.
- "It compiles, so it should work."
- "Omitted: the e2e test" in a report. That is declared debt, not transparency.

## Before calling it done

- [ ] One test crosses each new surface.
- [ ] It fails if the surface is removed (check once).
- [ ] Real transport, real store; nothing global mocked.
- [ ] The report states the command, the result, and what was not covered.
