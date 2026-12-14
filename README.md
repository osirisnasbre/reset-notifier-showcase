[Portfolio](https://github.com/osirisnasbre)  /  [Systems](https://github.com/users/osirisnasbre/projects/7)

# Reset Notifier

A Node.js service that follows usage quotas and sends Discord notifications when a limit is reached or access returns. Its most important distinction is between **a reset that the clock predicts** and **a reset that a fresh reading confirms**.

## When the countdown reaches zero

Suppose a quota runs out at 14:00 and the next reset is expected at 15:00. The service sends the exhaustion alert once. A second reading at 14:05 still shows the same limit, so the status display stays current without another mention.

At 15:00 the display can show that recovery is expected. The clock alone cannot tell whether the account is usable. The notification waits for a new reading that confirms availability. If a reset happens early, that reading can trigger the recovery message before the estimate.

```mermaid
stateDiagram-v2
    Available --> Exhausted: Limit reached
    Exhausted --> Expected: Estimated time passes
    Expected --> Available: Recovery observed
    Exhausted --> Available: Early recovery observed
```

## From local readings to Discord

A collector reads the local usage state. A standalone status command lets someone inspect the same information without sending a report. In monitoring mode, collectors send readings to a central hub that tracks each person and usage window separately.

The hub maintains two kinds of messages.

| Message | Purpose |
| --- | --- |
| Status list | An existing message is edited as readings change. It can show current usage and expected recovery. |
| Notification | A temporary alert draws attention to a transition, then expires so the channel stays readable. |

The hub stores the identifiers of the status messages. If someone deletes a list, the service can recreate it and remember its replacement while leaving the other lists in place.

## Testing the timing

The integration suite uses a local server, a simulated Discord webhook and a controllable clock. It advances through repeated readings, early recovery, scheduled estimates and alert expiration. It also checks that one person’s quota change does not trigger a mention for another person.

The quality of a confirmation depends on the collector. If fresh readings stop arriving, the expected time remains an estimate.

**Runtime** · Node.js 22 or newer and JavaScript. Integration tests also use Python 3.
