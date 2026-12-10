# test-candidate-data

Candidate data for rezoomme (`../rezoomme`). rezoomme's `CLAUDE.md` defines the file formats and rules.

## Rules

- The records here are notional sample data for UI layout, plus records Tim adds through the dashboard. They are not evidence. They must never feed `context/`, resumes, or cover letters in the careers repo (`~/Home/careers`). The same applies to reads through the rezoomme MCP server.
- Bullets (`copy`) in accomplishments are immutable: only add them through rezoomme.
- Change records through the rezoomme dashboard, GraphQL or MCP, not by hand, while the stack runs: the server loads the files into Mongo only at boot.
