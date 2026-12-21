[Lautn Network News](../README.md) &nbsp; / &nbsp; 018 &nbsp; · &nbsp; Lab test

# Checking for enough room before sending

**Milestone · December 11, 2026** &nbsp; · &nbsp; Published December 21, 2026 · Retrospective

What should happen if a transfer can start but the devices involved have too little capacity to finish it?

We added a check before sending. In the lab, the software could decline a transfer when capacity was insufficient and free the resources it had set aside. We also tested a case where an alternative became available after an interruption.

The limits in this experiment were set by the test. Finding suitable limits for real hardware will take more work.

---

[← Letting several parts of a transfer travel at once](017-several-parts.md) &nbsp; · &nbsp; [All posts](../README.md) &nbsp; · &nbsp; [A longer journey for a test message →](019-several-devices.md)
