# TRP 1 – MCP Setup Challenge Report

## 1. What I Did
- Set up VS Code with **Tenx MCP Analysis server**
- Created `.github/copilot-instructions.md` rules file
- Configured `.vscode/mcp.json` to connect to `tenxfeedbackanalytics`
- Authenticated MCP server with GitHub
- Verified MCP tools in Copilot Chat (Agent mode)
- Iteratively refined rules file based on agent behavior

## 2. What Worked
- Explicit workflow and role definition improved agent clarity
- Agent followed project structure and coding style
- Reduced hallucinations by enforcing constraints
- MCP server logged interactions correctly in the background

## 3. What Didn’t Work
- “Add Server” initially disappeared due to invalid/missing `.vscode/mcp.json`
- Initial rules file too minimal → agent jumped straight to coding without asking clarifying questions
- Minor JSON formatting errors caused extension to cancel MCP schema reading

## 4. Challenges & Troubleshooting
- MCP panel disappearing → solved by creating valid `.vscode/mcp.json` and reloading VS Code
- GitHub authentication redirect sometimes failed → manually pasted URL when needed
- Iterative agent testing needed to align with desired workflow

## 5. Insights Gained
- Rules significantly influence agent behavior and predictability
- Workflow constraints matter more than verbosity
- Explicit “do not” rules prevent unintended behavior
- MCP allows agent interactions to be **measured and evaluated non-invasively**
- AI agents are more effective when treated as **collaborators** with clear instructions

## 6. Artifacts Submitted
- `.github/copilot-instructions.md` – final rules file
- `.vscode/mcp.json` – MCP server configuration
- `docs/mcp-setup.md` – Task 1 setup documentation
- `docs/rules-experiments.md` – Task 2 experimentation
- `README.md` – repo overview
