[Portfolio](https://github.com/osirisnasbre)  /  [Systems](https://github.com/users/osirisnasbre/projects/7)

# Reset Notifier

**Technology** · JavaScript, Node.js and Discord

## Overview

Reset Notifier sends a Discord message when a usage quota runs out and another when it becomes available again. Someone who reaches a limit can switch tasks and wait for the second message instead of repeatedly checking a dashboard. A local status view also lets them check availability on demand.

## Design challenge

Several readings in a row can describe the same exhausted quota. Sending a message for every reading would quickly bury the useful update. The project tracks each usage window so it can recognize a change in availability. Integration tests use a simulated Discord destination to check delivery.

## Why there is no download

A working installation depends on private account readings and a designated Discord destination. This portfolio entry describes the notification behavior without bundling those connections.

---

**Project showcase** · This repository contains only the project description. The source and release files are private.
