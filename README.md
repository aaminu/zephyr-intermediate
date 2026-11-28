

# L6 Homework – Latency Investigation and Tracing

## Response-Time Guarantee

The control thread must dequeue each event within 10 ms of its `ready_ms` timestamp.

The start latency is calculated using:

```c
latency_ms = start_ms - event.ready_ms;
```

A deadline miss occurs when the latency exceeds 10 ms. Every deadline miss is counted, while repeated warning messages are rate-limited.

## Root Cause

The original application assigns priority 7 to the control thread and priority 4 to the maintenance thread.

In Zephyr, smaller numerical priority values represent higher scheduling priorities. When both threads become ready, the scheduler selects the maintenance thread first.

The maintenance thread performs a 45 ms busy wait, delaying the execution of the control thread beyond its 10 ms deadline.

## Correction

The priorities were swapped, assigning priority 4 to the control thread and priority 7 to the maintenance thread.

This allows the control thread to execute before the maintenance workload. The event generation period, maintenance workload and deadline detector remained unchanged.

## Measurement Results

| Parameter | Before | After |
|---|---:|---:|
| Control priority | 7 | 4 |
| Maintenance priority | 4 | 7 |
| Event period | 250 ms | 250 ms |
| Maintenance workload | 45 ms | 45 ms |
| Response-time deadline | 10 ms | 10 ms |
| Events measured | TBD | TBD |
| Maximum latency | TBD | TBD |
| Deadline misses | TBD | TBD |

## Runtime Investigation

The kernel shell was used to inspect the thread priorities and states.

CTF traces were captured using the POSIX tracing backend and decoded using Babeltrace. The `ctrl_ready` and `ctrl_done` application trace events were used to correlate control event sequences with the kernel scheduler events.

The latency measurements, kernel shell output and decoded scheduler events are stored in the `evidence/before/` and `evidence/after/` directories.

## Conclusion

TBD – summarize the observed improvement and confirm whether the 10 ms response-time requirement was satisfied during the corrected experiment.
