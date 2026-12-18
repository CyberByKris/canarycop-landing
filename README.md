# Canary Cop

Canary Cop is a personal CyberByKris prototype for detecting bursts of suspicious local filesystem activity. The reviewed v0.1 implementation watches a designated folder recursively, classifies modified, moved, and deleted events, and raises a console alert when ten relevant events occur within ten seconds.

This repository currently contains the public project landing page. The detector source reviewed for this documentation is not included in the public repository.

## Security problem

Rapid file changes can indicate accidental bulk operations or destructive activity. Canary Cop explores a narrow detection control: observe filesystem events, count relevant activity in a short time window, and make an abnormal burst visible to a local operator.

It is a detection prototype, not an endpoint-protection product. It does not stop filesystem activity, restore files, identify intent, or replace backups and endpoint security controls.

## Design objectives

- Keep monitoring local to the host.
- Limit detection to explicit filesystem event types.
- Use a simple, reviewable threshold instead of opaque scoring.
- Alert without modifying monitored content.
- Treat displayed file paths as potentially sensitive operational data.

## Reviewed v0.1 capabilities

- Recursive monitoring through Python's `watchdog` observer.
- Detection of modified, moved, and deleted events.
- A timestamp deque containing recent relevant events.
- A console alert at ten events within a ten-second window.
- Console reporting of detected event paths.
- Graceful observer shutdown after a keyboard interrupt.

The reviewed implementation has no email or SMS integration, machine-learning model, cloud API, automated response, rollback function, persistent event store, authentication layer, or encryption feature.

## Architecture

```mermaid
flowchart LR
  A[Monitored demo folder] -->|Recursive filesystem events| B[watchdog Observer]
  B --> C[CanaryEventHandler]
  C --> D{Modified, moved, or deleted?}
  D -- No --> E[Ignore event]
  D -- Yes --> F[Timestamp deque]
  F --> G{10 events within 10 seconds?}
  G -- No --> H[Console event log]
  G -- Yes --> I[Console alert]
  I --> J[Clear event buffer]
```

### Trust boundaries

- The observer accepts local filesystem notifications from the operating system.
- Event paths cross from the monitored folder into process memory and console output.
- The prototype does not transmit events over a network.
- Console output should be protected because file paths can disclose personal or operational context.

## Detection workflow

1. Start the local observer against a designated test folder.
2. Receive recursive filesystem events.
3. Ignore event types outside modified, moved, and deleted.
4. Remove timestamps older than ten seconds.
5. Add the current event and compare the count with the threshold.
6. Print the event and raise a console alert when the threshold is reached.

Representative sanitized output based on the reviewed console behavior:

```text
Canary Cop prototype monitoring: /demo/CanaryTest
Detected MODIFIED -> /demo/CanaryTest/sample.txt
ALERT: 10 suspicious events in the last 10 seconds.
```

The example is illustrative and contains no captured personal path or live monitoring data.

## Technology

- Python
- `watchdog`
- Local filesystem notifications
- In-memory timestamp queue
- Console output

## Validation status

The reviewed Python file passes static syntax parsing. No automated test suite was found with the implementation, and no live destructive-activity test was performed for this documentation update.

## Limitations

- A fixed threshold can produce false positives during legitimate bulk operations.
- The prototype does not distinguish malicious behavior from normal user or application activity.
- Events and alerts are not persisted.
- File paths are printed to the console and may be sensitive.
- The watched folder and threshold are defined in source rather than a validated configuration interface.
- The public repository does not currently include the detector source or a reproducible test harness.
- The landing page contains forward-looking product concepts that are not implemented by the reviewed v0.1 prototype.

## Safe evaluation

Use only a disposable demonstration folder containing synthetic files. Do not use production, customer, employer-owned, or irreplaceable data. Backups and independent endpoint protection remain necessary.

## License

No software license is currently included in this repository. No permission to reuse detector source should be inferred from this documentation.
