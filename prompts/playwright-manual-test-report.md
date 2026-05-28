---
mode: agent
description: "Manually navigate to https://www.musicotec.com/ and create a music rider"
tools: ['changes', 'search/codebase', 'edit/editFiles', 'fetch', 'openSimpleBrowser', 'problems', 'runCommands', 'runTasks', 'runTests', 'search', 'search/searchResults', 'runCommands/terminalLastCommand', 'runCommands/terminalSelection', 'testFailure', 'microsoft/playwright-mcp/*']
model: 'Claude Sonnet 4.5'
---

# Testing Instructions

1. Use the Playwright MCP Server to navigate https://www.musicotec.com/ website, and log in. Credentials will be taken from the .env file to access the website.
2. Navigate and create a new music rider using a list of musicians defined in the .env file.
3. For the musicians you need to:
For instance:
If musician is "Bajo: Emilio", then select Bajo icon placed in the "Instrumentos de cuerdas" area and drag it to "dropzone".
"Emilio" needs to be stored as Bajo for the icon description (//input[@placeholder="Nombre"]).
Same for the other musicians.
4. Report back in clear, natural language:
   - What steps you performed (navigation, interactions, assertions).
   - What you observed (outcomes, UI changes, accessibility results).
   - Any issues, unexpected behaviors, or accessibility concerns found.
5. Reference URLs, element roles, and relevant details to support your findings.
6. Create a PDF document with the file name included in .env file

Example report format:

- **Scenario:** [Brief description]
- **Steps Taken:** [List of actions performed]
- **Outcome:** [What happened, including any assertions or accessibility checks]
- **Issues Found:** [List any problems or unexpected results]

Generate a .md file with the report in the `manual-tests` directory and include any relevant screenshots or snapshots.
Take screenshots or snapshots of the page if necessary to illustrate issues or confirm expected behavior.
Close the browser after completing the PDF creation and all manual tests.