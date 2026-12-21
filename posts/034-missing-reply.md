[Lautn Network News](../README.md) &nbsp; / &nbsp; 034 &nbsp; · &nbsp; Lab test

# A missing reply doesn't mean nothing happened

**Milestone · December 17, 2026** &nbsp; · &nbsp; Published December 21, 2026 · Retrospective

A service can receive a request just before the connection breaks. If the app immediately tries again, the service may do the same work twice.

We deliberately held back a reply after our test service received a request. Then we interrupted the connection. The prototype recorded the outcome as unconfirmed and the service saw just one request.

For a future user, the useful distinction is simple. Sometimes the most accurate answer an app can give is that it doesn't yet know what happened.

---

[← Stopping when a required connection goes away](033-lost-connection.md) &nbsp; · &nbsp; [All posts](../README.md) &nbsp; · &nbsp; [An owner can change their mind mid-transfer →](035-withdrawing-permission.md)
