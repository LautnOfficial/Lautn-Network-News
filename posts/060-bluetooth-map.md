[Lautn Network News](../README.md) &nbsp; / &nbsp; 060 &nbsp; · &nbsp; Android 15 emulators

# Did the Bluetooth dot actually appear on screen?

**Milestone · December 21, 2026** &nbsp; · &nbsp; Published December 21, 2026

In one of our tests, Android reported a nearby device before the map had finished drawing its dot. A check that stopped at the first response could pass without telling us what a person would see.

We added a check of the screen itself. On both emulators, we saw the dot, switched to Home and came back to the map. The dot was still there. After one device stopped sending signals, the dot and its line disappeared from the other screen.

We reviewed seven screenshots from the completed run. The next question is how the same experience holds up on physical devices.

---

[← Two Android emulators find each other over Bluetooth](059-bluetooth-without-wifi.md) &nbsp; · &nbsp; [All posts](../README.md) &nbsp; · &nbsp; [Preview 15 reaches a physical Android phone →](061-preview-15-phone.md)
