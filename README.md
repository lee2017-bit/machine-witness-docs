# Machine Witness

> Working title: "Near-Miss Radar". Renamed to Machine Witness on 2026-12-08 because another Codegeist 2026 entry uses that name.

Robots and forklifts already see the close calls nobody reports. **Machine Witness** is an Atlassian Forge app for Jira that collects near misses from machines and people, matches a person's report to the machine event at the same spot, raises hotspots as Jira work items, and verifies whether each fix worked. A Teamwork Graph connector makes each zone's close-call log available to Rovo Search and Chat.

- Source code: https://github.com/lee2017-bit/machine-witness
- [Setup guide](SETUP.md)
- [Machine event format](EVENT_SCHEMA.md)
- [Open skill for MCP clients](SKILL.md): how agents should use the Machine Witness tools on the Atlassian MCP server
- [How reliable the fix check is](VERIFICATION_STUDY.md): 300,000 simulated fixes run through the app's own decision code
- [Privacy policy](PRIVACY.md)
- [Support](SUPPORT.md): questions and bug reports go to [Issues](https://github.com/lee2017-bit/machine-witness-docs/issues)

Built for Atlassian Codegeist 2026. Runs entirely on Atlassian Forge (no egress). It is observation analytics, not a functional safety system.
