[Lautn Network News](../README.md) &nbsp; / &nbsp; 050 &nbsp; · &nbsp; Preview 14 · Local test

# Clearing the map sooner when someone stops a search

**Milestone · December 20, 2026** &nbsp; · &nbsp; Published December 21, 2026 · Retrospective

When someone taps Stop, a neighbor's map can show the change sooner than it could after an unexpected loss of signal.

In our local test, a device that received the notice removed the dot and line on its next refresh. Station kept listening for other participants. If the notice never arrives, the app still waits briefly in case the signal returns.

We also installed Preview 14 on a physical Android phone and checked the empty map. The timing test ran separately on one computer.

---

[← What happens to a dot when a device comes back?](049-rediscovery.md) &nbsp; · &nbsp; [All posts](../README.md) &nbsp; · &nbsp; [Choosing Ethernet for a nearby search →](051-ethernet-choice.md)
