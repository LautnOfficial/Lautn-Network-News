[Lautn Network News](../README.md) &nbsp; / &nbsp; 069 &nbsp; · &nbsp; Android emulator

# Android pauses a nearby search when the battery runs low

**Milestone · December 21, 2026** &nbsp; · &nbsp; Published December 21, 2026

What happens if the battery runs low while the phone is still looking for nearby devices?

We changed the battery reading on an Android emulator during a Bluetooth search. A warning appeared while the search was still running. When the charge fell further, the search stopped and the app explained how to start again. As the charge rose, the search button returned. The app waited for us to tap it.

We checked the warning, the pause and the manual restart. Measuring how much charge this saves will take a separate test on a physical phone.

---

[← Station can recognize a PC that runs without a battery](068-desktop-power.md) &nbsp; · &nbsp; [All posts](../README.md) &nbsp; · &nbsp; [Zoom out to see the whole map →](070-map-overview.md)
