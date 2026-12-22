[Portfolio](https://github.com/osirisnasbre)  /  [Systems](https://github.com/users/osirisnasbre/projects/7)

# Reset Notifier

Reset Notifier follows usage quotas and sends a Discord alert when a limit is reached or access returns. It also keeps a status list for each person, so someone can check their remaining allowance without waiting for a notification or scrolling through a channel full of past readings.

I wanted to answer a practical question during a work session. If I put a task aside because a quota ran out, when can I actually pick it back up? A countdown gives me a time to plan around. A fresh reading gives me evidence that the account is available again. The service treats those as separate pieces of information.

<table>
<tr>
<td width="33%" valign="top"><strong>Environment</strong><br>Discord notifications</td>
<td width="33%" valign="top"><strong>Focus</strong><br>Quota monitoring</td>
<td width="33%" valign="top"><strong>Highlight</strong><br>Reset detection</td>
</tr>
</table>

<details>
<summary><strong>Contents</strong></summary>

1. [Technical stack](#technical-stack)
1. [A reset that arrives late](#a-reset-that-arrives-late)
1. [From a local reading to a shared channel](#from-a-local-reading-to-a-shared-channel)
1. [Two different jobs for Discord messages](#two-different-jobs-for-discord-messages)
1. [What survives a restart](#what-survives-a-restart)
1. [Testing without waiting for a real reset](#testing-without-waiting-for-a-real-reset)
1. [Reading the display during an interruption](#reading-the-display-during-an-interruption)
1. [Operational limits](#operational-limits)

</details>

## Technical stack

| Technology | Role in this project |
| --- | --- |
| JavaScript and Node.js | Reporters collect readings. The hub receives them over HTTP, compares them with earlier observations and decides when to notify the user. |
| Discord API | The messaging layer sends notifications and edits existing status messages so a routine refresh can update the same display. |
| PowerShell and VBScript | Windows startup scripts launch the reporter in the background. Linux installations use systemd services and timers. |
| Node.js and Python 3 tests | The Node.js test runner checks the provider list. A separate Python test checks how notices appear in the list. |

## A reset that arrives late

Imagine a quota runs out at 14:00 and the next reset is expected at 15:00. The collector reports full usage. The hub updates the person's status list and sends a temporary notification. At 14:05 another reading still shows the same exhausted window. The list can reflect the newer observation without sending a second mention.

At 15:00 the service can mark the renewal as expected. If the computer that collects readings has gone to sleep, the hub has no new information about the actual quota. It keeps the estimate visible and waits. The person sees both the expected time and the age of the latest report.

Suppose the computer wakes up at 15:08 and still reports full usage. That reading does not justify a recovery alert. At 15:12 the next report shows fresh capacity. This is the point at which the service can send the confirmation. The notification arrives later than the original estimate, but its meaning is much more useful to someone deciding whether to return to work.

```mermaid
stateDiagram-v2
    accTitle: From an exhausted quota to confirmed recovery
    accDescr: The estimated reset changes what the list shows. A report with fresh capacity confirms recovery, even before the estimate.
    Available --> Exhausted: Limit reached
    Exhausted --> Expected: Estimate passes
    Expected --> Available: Capacity observed
    Exhausted --> Available: Early recovery
```

The opposite case matters just as much. If a fresh report shows recovery before the expected time, there is no reason to wait for the countdown. The transition can be confirmed immediately. The diagram shows the distinction between the state displayed to a person and the observation needed to trigger a message.

## From a local reading to a shared channel

A local collector obtains the current usage figures. A standalone status command gives someone a way to inspect those figures without sending a report. In monitoring mode, the collector sends a structured reading to a central Node.js service. This separates the work that depends on the local computer from the work of maintaining the Discord display.

```mermaid
sequenceDiagram
    accTitle: What appears in Discord when a quota resets late
    accDescr: The hub edits the list while the collector is offline. Only a fresh report showing available capacity triggers a recovery notice.
    participant C as Collector
    participant H as Hub
    participant D as Discord
    C->>H: 14:00 · Limit reached
    H->>D: Edit list and send alert
    C->>H: 14:05 · Still at limit
    H->>D: Update list
    Note over C,H: Collector goes offline
    H->>D: 15:00 · Show expected reset
    C->>H: 15:08 · Still at limit
    H->>D: Update list
    C->>H: 15:12 · Capacity available
    H->>D: Edit list and confirm recovery
```

The hub organizes readings by person and usage window. Each window has its own percentage, duration and expected reset time. Two people can reach the same limit at different moments. A single person can also have several limits that renew on different schedules. Treating the entire account as a single percentage would lose those distinctions.

Consider someone whose short window has recovered while another allowance remains exhausted. A broad “everything is available” message could send them back to a task that still cannot run. Keeping individual windows visible lets the reader decide which work the new capacity supports.

### What a reading contributes

The percentage tells the service how much of an allowance the collector observed in use. The window duration describes the period the figure applies to. The reset time tells the reader when that period is expected to change. The time of the report says how recently the collector checked. Keeping these values separate makes several otherwise ambiguous situations easier to explain.

A reading of zero, for example, can describe an allowance that has just renewed. It can also be the first report from a person who has barely used the service. Only the first case could represent recovery from a previously exhausted window. A single reading can describe the current state, but recognizing the event requires the preceding observation.

The integration tests include a small version of this distinction. Both people receive renewed windows. Only one of them had reached a limit. Their lists both need to show the new percentages, while the person who still had capacity throughout the earlier window should receive no recovery alert.

### Where an estimate belongs

A wall clock is useful even when it has no authority to confirm a transition. A person planning their next hour may want to know whether renewal is due in five minutes or tomorrow. That information belongs in the persistent display, where someone can read it on their own schedule.

The decision to interrupt a person uses a stricter standard. Reaching a timestamp does not add another reading to the history. The hub can refresh the list when time advances while reserving recovery notices for the reporting path. That split makes a delayed collector easier to recognize. The display can acknowledge a missed estimate without creating a confident message that later has to be contradicted.

## Two different jobs for Discord messages

| Message | What the reader needs | How the service handles it |
| --- | --- | --- |
| Status list | A place to check current readings | Edits an existing message for that person |
| Temporary notice | A reason to look at the channel now | Mentions the affected person and schedules removal |
| Estimated renewal | A time to plan around | Updates the list while awaiting a fresh reading |

A permanent list solves a navigation problem. Repeatedly posting a new dashboard would move the useful information farther down the channel every time the collector ran. The hub remembers each list's message identifier so it can edit the same post. It uses the latest reported reading for the update time, keeping the distinction between a fresh observation and a routine refresh visible.

The hub compares the rendered content and update time with its previous version. A periodic recheck gives it a chance to discover that a list has disappeared even if the readings remain unchanged. If Discord reports that a stored message no longer exists, the service creates a replacement and remembers its new identifier. The other person's list stays where it was.

Temporary notices serve a narrower purpose. The hub groups pending events into messages and directs each mention to the affected person. A successful delivery starts a one-minute lifetime. Removing the notice keeps the status list useful after the moment of interruption has passed. Someone returning later can still see the current state without reading an old alert as if it were new.

### An example with two readers

Suppose two colleagues share a Discord channel. One runs a long task and reaches the end of a short allowance. The other is waiting for a separate window to renew. Both can read the same channel, but the first person's limit should only interrupt the first person.

The hub groups pending messages by person. The notice identifies the intended recipient and restricts the permitted mention to that account. The test examines both the visible mention and the recipient information sent alongside it. Seeing the right name on screen would be an incomplete check if the delivery request could also notify other readers.

As additional readings arrive, the second person's list can continue to change independently. An updated percentage, a revised estimate or another reading with the same value may all affect the information available to someone consulting that list. None of those events requires a new message simply because the first person recently received one.

### How the hub handles several changes at once

A collector can report changes in several windows together. Sending a separate message for every line would make simultaneous changes particularly noisy. The hub converts the events into readable lines, groups those lines into batches and keeps pending work associated with the appropriate list.

The batching logic measures the combined message as it adds each line. When the next line would cross the configured text budget, the hub starts a new batch. This keeps related information together while giving a larger update a way to span more than one delivery.

The pending list also gives the hub a place to separate the act of recording a change from the act of announcing it. A display update alone does not consume an outstanding notification. Successful notice delivery is the point at which the service can record the temporary message's identifier and schedule its removal.

## What survives a restart

A restart can happen after a notice has been delivered but before its scheduled removal. A timer kept only in memory would disappear with the process. The hub records the notice identifier and the deadline, then revisits outstanding deadlines as part of its regular maintenance work.

The same idea applies to the permanent lists. Remembering which Discord messages already represent each person gives the service a way to resume editing them. The integration tests check both sides of that behavior by restarting the hub while a temporary notice exists and inspecting which messages remain after its deadline.

## Testing without waiting for a real reset

The integration suite starts the Node.js hub in a temporary directory and provides a local HTTP service that behaves like the Discord destination. The test controls the clock and keeps a record of messages created, edited and deleted. It can advance time through a full usage cycle without consuming a real allowance or sending a real mention.

One scenario begins with two people at five percent usage. Both readings rise to six percent. Their existing lists must reflect the new values, and the number of alerts must remain zero. One person then reaches the limit. The test checks the message content and the permitted mention recipient, including that the other person receives no mention.

The test advances beyond the estimate, sends another exhausted report and then supplies a confirmed recovery. Repeating the same recovered reading should produce no extra alert. A second cycle covers early recovery. Finally, the test removes one permanent list and verifies that the hub replaces exactly that list and records its new identifier.

### Making a timing problem reproducible

The test harness supplies the service with a clock it can move forward in deliberate steps. This lets the test examine a point immediately before a deadline and another point just after it. On an ordinary development machine, waiting for the same events in real time would make every repetition expensive and would make a failure near a boundary harder to reproduce.

The difference matters for notice cleanup. Checking the channel only after the deadline can show that a message eventually disappeared. It cannot establish that the message remained visible for the intended interval. The test checks its presence shortly before expiry and then verifies that only the original status lists remain afterward.

The local destination records changes to previously created messages as well as new posts. That makes it possible to distinguish a correct edit from a newly created message with identical text. Both results might look reasonable in a screenshot taken after cleanup. Only one preserves the stable location of the list that readers have been consulting.

### Recovering one missing list

The deletion scenario begins with two known list identifiers. The test removes one message from the simulated destination and advances the clock far enough for the hub to revisit the lists. It then checks the resulting set of identifiers. Exactly one of the original identifiers should survive, and the newly created message should be a status display.

A final check compares the identifiers recorded in the saved hub state with the messages present at the destination. Without that step, the service could appear to have fixed the channel while still referring to the deleted message on disk. The next refresh might then repeat the repair and produce another unwanted post.

## Reading the display during an interruption

When a notice and the permanent list seem to disagree, the first question is when each one was produced. A person may open the channel near the end of a temporary alert's lifetime, after another report has already changed the persistent list. The list carries the most recent reported state. The notice describes a transition that happened at a particular moment.

If the latest report is older than expected, a local status check can help establish whether the collector has a current reading. Someone investigating an interruption can then distinguish a stale local observation from a delay in reporting or delivery. That distinction is useful even when the final explanation lies outside the notifier itself.

### Separating a missed alert from an expired one

Imagine that a reader returns to Discord several minutes after a reset. The new allowance appears in the list, yet the reader sees no mention in the channel. The same screen could follow two very different sequences of events. The service might have sent a notice and removed it after its one minute lifetime. Alternatively, the previous reading may never have established the condition that would make this change worth announcing.

A useful investigation begins with the last observation before recovery. Was the account reported as exhausted, or did the collector simply go quiet while some allowance remained? Then compare the first fresh observation after recovery with the delivery record and the time the reader opened the channel. That order keeps the investigation focused on the decision the hub could make from the information available at the time.

The distinction also explains why the permanent display remains useful to someone who keeps notifications muted. They can check the latest reading without having to reconstruct a series of short messages that have already expired.

## Operational limits

The timestamp of the most recent reading is essential context. A disconnected collector can leave a plausible percentage on screen long after the account has changed. A Discord delivery failure can also delay what readers see. The tests cover controlled message behavior and simulated timing. A real deployment still depends on the collectors, the hub and the delivery service being available.

**Runtime** · Node.js 22 or newer and JavaScript, with Python 3 for integration tests.
