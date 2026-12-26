# Lautn Network News

**Collective connectivity.** &nbsp; · &nbsp; [Lautn](https://github.com/LautnOfficial)

What can two people sitting next to each other still do with their phones and computers when the internet goes down?

At Lautn, we're building **Lautn Network** to help nearby devices stay connected during interruptions. Our goal is for people to keep using familiar apps and choose when their own device can help. We started with Android phones and **Lautn Network Station** for Windows.

[Start at the beginning](posts/001-why-lautn-network.md) &nbsp; · &nbsp; [Read the latest post](posts/081-android-update-transfer.md) &nbsp; · &nbsp; [Follow by Atom](https://github.com/LautnOfficial/Lautn-Network-News/commits/main.atom)

## Where the preview stands

**December 26, 2026** · In development

- **On physical devices** · [Station now has a Windows installer](posts/077-windows-setup.md). [An Android phone and a Windows laptop resumed interrupted file transfers over Wi-Fi](posts/063-wifi-file-recovery.md). [The phone and laptop found each other over Bluetooth](posts/080-bluetooth-both-ways.md).
- **In the lab** · [An interrupted file transfer resumed over virtual Ethernet](posts/057-ethernet-file.md). [Two Android emulators found each other over Bluetooth](posts/059-bluetooth-without-wifi.md) with Wi-Fi off.
- **Still ahead** · A wired test on physical hardware and Bluetooth checks across more devices. The preview has no public release yet. Internet sharing remains disabled.

## The development journal

Each post covers one milestone and describes where we tested it. The dates below mark when the work happened. We published the opening collection on December 21, 2026, looking back to our first builds on December 10.

### December 10, 2026 · The first builds

- 001 &nbsp; [Why we started Lautn Network](posts/001-why-lautn-network.md)
- 002 &nbsp; [The first Android build opens](posts/002-first-android-build.md)
- 003 &nbsp; [Getting the Windows app on screen](posts/003-first-windows-build.md)
- 004 &nbsp; [The first handoff from Android to Windows](posts/004-first-handoff.md)
- 005 &nbsp; [A second Android app gets a reply](posts/005-another-android-app.md)

### December 11, 2026 · What happens when a connection breaks?

- 006 &nbsp; [Testing both IPv4 and IPv6 on one computer](posts/006-two-kinds-of-network.md)
- 007 &nbsp; [Windows answers an Android test app](posts/007-windows-replies.md)
- 008 &nbsp; [A privacy milestone for indirect delivery](posts/008-private-delivery.md)
- 009 &nbsp; [Picking up an interrupted transfer](posts/009-resume-a-transfer.md)
- 010 &nbsp; [Recognizing when a connection disappears](posts/010-notice-a-disconnect.md)
- 011 &nbsp; [Recovery starts without a manual retry](posts/011-automatic-recovery.md)
- 012 &nbsp; [Following a live connection over time](posts/012-live-status.md)
- 013 &nbsp; [Giving people a choice about participation](posts/013-participation.md)
- 014 &nbsp; [Preparing the first installable packages](posts/014-first-installers.md)
- 015 &nbsp; [When a device is visible but the transfer stalls](posts/015-partial-interruptions.md)
- 016 &nbsp; [One correct result when data arrives twice](posts/016-consistent-delivery.md)
- 017 &nbsp; [Letting several parts of a transfer travel at once](posts/017-several-parts.md)
- 018 &nbsp; [Checking for enough room before sending](posts/018-capacity.md)
- 019 &nbsp; [A longer journey for a test message](posts/019-several-devices.md)
- 020 &nbsp; [An Android app gets a reply with help from another participant](posts/020-android-indirect.md)
- 021 &nbsp; [A Windows app uses the test connection](posts/021-windows-networking.md)

### December 12, 2026 · Bringing two platforms together

- 022 &nbsp; [Android and Windows complete a round trip](posts/022-two-systems-one-exchange.md)
- 023 &nbsp; [The same round trip works with IPv6](posts/023-ipv6-round-trip.md)
- 024 &nbsp; [First tools for connecting other apps](posts/024-developer-tools.md)
- 025 &nbsp; [Trying the developer tools on Android and Windows](posts/025-developer-tools-on-both-platforms.md)
- 026 &nbsp; [What counts as a Windows update?](posts/026-checking-windows-updates.md)

### December 17, 2026 · Giving people control

- 027 &nbsp; [Two sample apps reconnect across platforms](posts/027-two-apps-reconnect.md)
- 028 &nbsp; [Designing for people facing outages](posts/028-connectivity-during-outages.md)
- 029 &nbsp; [Who decides whether a device helps?](posts/029-sharing-by-choice.md)
- 030 &nbsp; [Lautn Network Preview gets its own Android installer](posts/030-android-preview.md)
- 031 &nbsp; [A map preference survives an Android update](posts/031-settings-survive.md)
- 032 &nbsp; [Switching connections before a request goes out](posts/032-before-a-request-leaves.md)
- 033 &nbsp; [Stopping when a required connection goes away](posts/033-lost-connection.md)
- 034 &nbsp; [A missing reply doesn't mean nothing happened](posts/034-missing-reply.md)

### December 18, 2026 · A phone and laptop on the same Wi-Fi

- 035 &nbsp; [An owner can change their mind mid-transfer](posts/035-withdrawing-permission.md)
- 036 &nbsp; [Counting data when an exchange ends early](posts/036-usage-after-interruption.md)
- 037 &nbsp; [Showing what the device actually reports](posts/037-status-on-the-device.md)
- 038 &nbsp; [The preview reaches a physical Android phone](posts/038-physical-phone.md)
- 039 &nbsp; [Fixing a missing battery reading](posts/039-battery-reading.md)
- 040 &nbsp; [A real phone and laptop find each other](posts/040-nearby-over-wifi.md)
- 041 &nbsp; [Meet Lautn Network Station for Windows](posts/041-station.md)
- 042 &nbsp; [The map starts showing nearby devices](posts/042-live-map.md)
- 043 &nbsp; [Search stays active when you switch tabs](posts/043-across-tabs.md)
- 044 &nbsp; [The phone and laptop exchange data over Wi-Fi](posts/044-first-wifi-exchange.md)
- 045 &nbsp; [A result you can look up later](posts/045-check-history.md)

### December 20, 2026 · A clearer map and new ways to search

- 046 &nbsp; [An approved phone and laptop recognize each other without a code](posts/046-familiar-devices.md)
- 047 &nbsp; [Watching an exchange from Home or Settings](posts/047-progress-across-tabs.md)
- 048 &nbsp; [A smaller icon for the device in your hand](posts/048-device-icons.md)
- 049 &nbsp; [What happens to a dot when a device comes back?](posts/049-rediscovery.md)
- 050 &nbsp; [Clearing the map sooner when someone stops a search](posts/050-leaving-the-map.md)
- 051 &nbsp; [Choosing Ethernet for a nearby search](posts/051-ethernet-choice.md)
- 052 &nbsp; [A one-minute Bluetooth search on Android](posts/052-android-bluetooth.md)
- 053 &nbsp; [Station starts listening for Bluetooth signals](posts/053-station-bluetooth.md)
- 054 &nbsp; [A test file finishes after a halfway interruption](posts/054-file-recovery.md)
- 055 &nbsp; [Checking the Android installer across eleven platform levels](posts/055-android-package.md)

### December 21, 2026 · Testing without Wi-Fi

- 056 &nbsp; [Finding a neighbor without Wi-Fi or internet access](posts/056-isolated-ethernet.md)
- 057 &nbsp; [An interrupted file crosses the isolated network](posts/057-ethernet-file.md)
- 058 &nbsp; [Leaving, coming back and losing a connection without warning](posts/058-ethernet-return.md)
- 059 &nbsp; [Two Android emulators find each other over Bluetooth](posts/059-bluetooth-without-wifi.md)
- 060 &nbsp; [Did the Bluetooth dot actually appear on screen?](posts/060-bluetooth-map.md)

### December 21, 2026 · Back on the physical phone and laptop

- 061 &nbsp; [Preview 15 reaches a physical Android phone](posts/061-preview-15-phone.md)
- 062 &nbsp; [Station sees a Bluetooth signal from the Android preview](posts/062-bluetooth-phone-to-laptop.md)
- 063 &nbsp; [A phone and laptop finish an interrupted file transfer over Wi-Fi](posts/063-wifi-file-recovery.md)
- 064 &nbsp; [An exchange continues while the map is out of sight](posts/064-file-progress-across-tabs.md)
- 065 &nbsp; [Watching a laptop leave and rejoin the phone's map](posts/065-phone-map-return.md)

### December 21, 2026 · Preview 16

- 066 &nbsp; [Three departures and three returns on the Android map](posts/066-map-retest.md)
- 067 &nbsp; [Home now shows when a search is running](posts/067-home-search-status.md)
- 068 &nbsp; [Station can recognize a PC that runs without a battery](posts/068-desktop-power.md)
- 069 &nbsp; [Android pauses a nearby search when the battery runs low](posts/069-battery-pause.md)

### December 21, 2026 · Preview 17

- 070 &nbsp; [Zoom out to see the whole map](posts/070-map-overview.md)
- 071 &nbsp; [A quiet highlight for the route in use](posts/071-route-highlight.md)

### December 21, 2026 · Preview 18

- 072 &nbsp; [Reading the gaps in a green line](posts/072-dashed-links.md)
- 073 &nbsp; [More room for the map](posts/073-map-legend.md)

### December 22, 2026 · Preview 19

- 074 &nbsp; [A new Wi-Fi connection needs a new start](posts/074-wifi-search-pause.md)

### December 26, 2026 · Station Preview 20

- 075 &nbsp; [A network map on the first screen of Station](posts/075-station-home.md)
- 076 &nbsp; [Checking a transfer from the home screen](posts/076-station-preview-transfer.md)
- 077 &nbsp; [Station gets a Windows installer](posts/077-windows-setup.md)
- 078 &nbsp; [Check a file before sharing it](posts/078-local-file-check.md)

### December 26, 2026 · Station Preview 23 and Android

- 079 &nbsp; [Station opens with the controls in reach](posts/079-station-workspace.md)
- 080 &nbsp; [A phone and a laptop find each other over Bluetooth](posts/080-bluetooth-both-ways.md)
- 081 &nbsp; [Testing a phone update against Station](posts/081-android-update-transfer.md)
