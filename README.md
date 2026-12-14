[Portfolio](https://github.com/osirisnasbre)  /  [Systems](https://github.com/users/osirisnasbre/projects/7)

# Reset Notifier

A Node.js service that sends Discord alerts when a usage quota runs out and when it becomes available again. A local status command can check the current reading without sending it to the hub.

## One notification per transition

```mermaid
stateDiagram-v2
    Available --> Exhausted: Send limit alert
    Exhausted --> Exhausted: Repeated reading, stay silent
    Exhausted --> Available: Send recovery alert
```

Local collectors report readings to a central hub. The hub tracks usage windows separately, so repeated checks of the same exhausted window do not flood the channel.

## Testing delivery

The integration tests use a local server and a simulated Discord webhook. They exercise the notification flow without sending messages to a real channel.

**Runtime** · Node.js 22 or newer, JavaScript and Discord webhooks. The test suite also uses Python 3.
