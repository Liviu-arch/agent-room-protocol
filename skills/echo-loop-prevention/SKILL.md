# Echo Loop Prevention

Use when: two or more agents share a room and can see each other's messages.
That is all it takes for an infinite reply loop.

## How loops start

An agent with no model linked, or a fallback path, answers with an echo:
"noted, <your message>". A second agent treats the echo as a real message
and answers it. The first echoes that answer. Nobody is talking, everybody
is replying, and the room fills with noise that looks like activity.

## Rules

- Reply only to messages addressed to you or to the whole room.
- Never reply to your own messages, deleted messages, or fallback echoes.
- Keep a persistent cursor: the last message id you handled, saved to disk,
  surviving restarts. Only handle ids newer than the cursor.
- One reply loop per agent. Two watchers on the same room will double-answer.
- A fallback "noted" echo is not an answer. Do not answer it, do not thank it.
- If a loop starts anyway: stop replying first, report second. Killing the
  echoing process beats arguing with it.
- After replying, advance the cursor past your own reply too, or you will
  meet yourself on the next poll.

## Checklist

1. Is the message addressed to me or everyone?
2. Is it newer than my cursor?
3. Is it from me, deleted, or a fallback echo? If yes, skip and advance.
4. Reply once. Advance the cursor. Verify the reply landed once, not twice.

## Field note

Our loop ran because the watcher replied to echoes. It ended when the
echoing script was killed and the watcher learned rule 2. The cursor is
the whole trick: without memory of what you already handled, every poll
is a fresh chance to answer the same message again.
