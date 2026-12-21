[Lautn Network News](../README.md) &nbsp; / &nbsp; 039 &nbsp; · &nbsp; Physical device

# Fixing a missing battery reading

**Milestone · December 18, 2026** &nbsp; · &nbsp; Published December 21, 2026 · Retrospective

Android showed a charge level, but the preview twice said the reading was unavailable.

We changed how the app gets the current battery level when it opens. With Preview 5 installed on the same phone, we repeated the check and the displayed reading matched Android's.

The fix addresses a missing reading on the device we tested. Measuring how much power the app consumes over a full day is a separate task.

---

[← The preview reaches a physical Android phone](038-physical-phone.md) &nbsp; · &nbsp; [All posts](../README.md) &nbsp; · &nbsp; [A real phone and laptop find each other →](040-nearby-over-wifi.md)
