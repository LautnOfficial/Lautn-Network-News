[Lautn Network News](../README.md) &nbsp; / &nbsp; 036 &nbsp; · &nbsp; Lab test

# Counting data when an exchange ends early

**Milestone · December 18, 2026** &nbsp; · &nbsp; Published December 21, 2026 · Retrospective

If someone agrees to share a limited amount of data, what should the app count when the connection breaks halfway through?

Some data may have reached the device before the receiving app gets a chance to read it. We changed our test to check for that difference. The prototype counted the data that had already arrived, even when the exchange ended early.

We tested this with generated traffic in a closed environment. A mobile provider may measure usage differently.

---

[← An owner can change their mind mid-transfer](035-withdrawing-permission.md) &nbsp; · &nbsp; [All posts](../README.md) &nbsp; · &nbsp; [Showing what the device actually reports →](037-status-on-the-device.md)
