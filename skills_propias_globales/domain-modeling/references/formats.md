# Glossary and ADR formats

## GLOSSARY.md

List one entry per domain term, alphabetically (or grouped by subdomain in a multi-context repo).
One or two sentences: what it is and where its boundary lies. Name the words it replaces so
readers stop using them.

```markdown
## Order
A customer's confirmed request for one or more items, from checkout until delivery.
_Avoid_: purchase; basket for the confirmed request.

## Cart
The mutable selection of items before checkout. A cart is not an Order.
_Avoid_: basket when it could be confused with the UI component.
```

Keep schemas, endpoints, table names and implementation notes out of the glossary.

## docs/adr/NNNN-<slug>.md

One decision per file, numbered in order. Once accepted, leave the decision as written: a later
change is a new ADR that supersedes it.

```markdown
# NNNN: <short decision title>

- Status: proposed | accepted | superseded by NNNN
- Date: YYYY-MM-DD

## Context
The forces and constraints that made this a real decision.

## Decision
What we chose, in the present tense.

## Consequences
What becomes easier, what becomes harder, and what must be revisited.
```
