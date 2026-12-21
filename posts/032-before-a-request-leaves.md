[Lautn Network News](../README.md) &nbsp; / &nbsp; 032 &nbsp; · &nbsp; Lab test

# Switching connections before a request goes out

**Milestone · December 17, 2026** &nbsp; · &nbsp; Published December 21, 2026 · Retrospective

Suppose a connection disappears just as an app is about to send a request. Can the app take another available path without asking the person using it to start over?

In a controlled test, we made the first connection unavailable before the request went out. The prototype used an available alternative and received the expected reply.

That timing is important. Once a request might already have arrived, trying again can have a very different consequence.

---

[← A map preference survives an Android update](031-settings-survive.md) &nbsp; · &nbsp; [All posts](../README.md) &nbsp; · &nbsp; [Stopping when a required connection goes away →](033-lost-connection.md)
