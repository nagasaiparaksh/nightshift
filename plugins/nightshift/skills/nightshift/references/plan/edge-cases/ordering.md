# Ordering — which items this pack fits

## When it applies

This pack applies to items where the order in which events, updates, or operations are processed can affect the result.

## Cases

- **Out-of-order update** — an older update arrives after a newer update.
- **Duplicate delivery** — the same event or operation is delivered more than once.
- **Stale result** — a slower operation finishes after a newer operation.
- **Replay** — previously processed events are processed again.

## Example lines

- WHEN an older update arrives after a newer update THEN the newer value is not silently overwritten by the older update
- WHEN the same event is delivered twice THEN the second delivery does not create an unintended duplicate effect
- WHEN a slower operation finishes after a newer operation THEN the stale result does not overwrite the newer result
- WHEN previously processed events are replayed THEN their side effects are not applied twice