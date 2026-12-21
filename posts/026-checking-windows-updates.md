[Lautn Network News](../README.md) &nbsp; / &nbsp; 026 &nbsp; · &nbsp; Windows lab

# What counts as a Windows update?

**Milestone · December 12, 2026** &nbsp; · &nbsp; Published December 21, 2026 · Retrospective

A familiar filename alone tells you very little about an installer. We added checks to confirm which application a Windows package belongs to, whether the version moves forward and whether the package has a valid signature.

Our test accepted the expected change in version. A separate check rejected an unsigned Windows package.

The Windows preview still needs a publisher signature before we can describe it as ready for public distribution.

---

[← Trying the developer tools on Android and Windows](025-developer-tools-on-both-platforms.md) &nbsp; · &nbsp; [All posts](../README.md) &nbsp; · &nbsp; [Two sample apps reconnect across platforms →](027-two-apps-reconnect.md)
