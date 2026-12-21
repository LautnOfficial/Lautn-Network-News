[Lautn Network News](../README.md) &nbsp; / &nbsp; 055 &nbsp; · &nbsp; Android package checks

# Checking the Android installer across eleven platform levels

**Milestone · December 20, 2026** &nbsp; · &nbsp; Published December 21, 2026 · Retrospective

Before moving Preview 15 onto a phone, we compared it with Preview 14. We wanted to know whether Android would recognize the same app, a newer version and the expected signature.

Signature checks passed for eleven Android platform levels spanning Android 8 through 16. The two oldest levels reported a warning about a newer signature format and accepted the compatible signature.

Those were eleven checks on the installer. In a separate Android 13 emulator run, the app installed and showed its home screen, but the system interface stopped responding. We still need more installation tests on physical phones.

---

[← A test file finishes after a halfway interruption](054-file-recovery.md) &nbsp; · &nbsp; [All posts](../README.md) &nbsp; · &nbsp; [Finding a neighbor without Wi-Fi or internet access →](056-isolated-ethernet.md)
