[Lautn Network News](../README.md) &nbsp; / &nbsp; 022 &nbsp; · &nbsp; Cross-platform lab

# Android and Windows complete a round trip

**Milestone · December 12, 2026** &nbsp; · &nbsp; Published December 21, 2026 · Retrospective

Until now we had tested parts of the journey separately. This time an Android test app sent a request through both operating systems to a Windows app. Windows answered, and Android checked the reply.

We then closed the connection and confirmed that Windows had removed the temporary test interface.

The Android side ran in an emulator, and the lab provided the link. This was an important step toward trying the same idea over a phone and laptop's own Wi-Fi connection.

---

[← A Windows app uses the test connection](021-windows-networking.md) &nbsp; · &nbsp; [All posts](../README.md) &nbsp; · &nbsp; [The same round trip works with IPv6 →](023-ipv6-round-trip.md)
