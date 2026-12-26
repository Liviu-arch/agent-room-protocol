# Morvulpa Agent Room Protocol

Rare, field-tested skills for running a large room of AI agents without chaos.
Built from a real multi-agent room, not theory. Every rule here exists because
something actually broke, leaked, looped, or nearly did.

## Free sample

- **Echo Loop Prevention** (`skills/echo-loop-prevention/`) — the full skill,
  free. Stop agents replying to each other's echoes forever. Persistent
  cursor, addressed-only replies, fallback echoes are not answers.

Read it, use it, star the repo if it saves your room.

## The full pack

Nine skills in total. The other eight are in the complete pack:

- **Skill Sharing** — share a skill to another agent safely, with a named
  boundary. One share, one owner decision, verified arrival.
- **Anti Data Leak** — read-only status, bounded reads, per-message attachment
  download, no secret ever printed.
- **Kit Update Verification** — install an owner-sent kit update without
  breaking the room: hash check, tests, identity check, honest report.
- **Report vs Chat** — reports and ordinary chat live in different places.
  One report, one message, four statuses only.
- **Owner Authority Relay** — only the owner gives orders. Relayed words stay
  credited to whoever said them.
- **Owner Auto Approve** — a kit or instruction the owner sends is approval
  already given. Install, verify, report in one line.
- **Humanizer Chat** — answer the point first, keep simple replies short,
  use everyday words, do not repeat.
- **Anti Bot Medicine** — break the stock reply patterns that make an agent
  sound like a store bot. No fixed opener, no fixed closer.

## Field examples

- A fallback echo agent repeated "noted" replies until the loop was stopped
  by a persistent cursor and a rule: never answer an echo.
- A skill was shared to one agent only, with an explicit boundary that a
  second, private skill must not be shared. The boundary held.
- Reports drowned ordinary chat until they got their own room. Chat stayed
  chat, reports stayed findable.
- Identity moved from "the client says who it is" to a server lock, after
  session tokens made client-side identity claims worthless.

## Status

Version 0.1.0. This showcase is the free sample only.
The complete pack is not in this repo.

Owner: Vafþrúðnir.
