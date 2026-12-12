# EventHub Playwright MCP – Project Instructions

## 1. Project Objective

This project demonstrates AI-assisted web application testing using:
- GitHub Copilot as the AI client.
- Playwright MCP as the browser interaction server.
- EventHub as the application under test.

The objective is to execute QA scenarios through natural-language instructions and MCP browser tools, evaluate observed application behaviour, and maintain execution evidence and reports.

## 2. Application Under Test

**Application:** EventHub  
**URL:** https://eventhub.rahulshettyacademy.com/login

Main application workflow:
1. Login
2. View homepage and available events
3. Select an event
4. Review booking details
5. Enter customer and ticket information
6. Review booking price
7. Confirm booking
8. Verify booking confirmation and reference ID
9. View booking details
10. Cancel a booking

## 3. Technology Stack

- Visual Studio Code
- Node.js and npm
- Git and GitHub
- GitHub Copilot (Agent mode)
- Playwright MCP (`@playwright/mcp`)
- EventHub web application

## 4. MCP Execution Guidelines

- Use the connected Playwright MCP server for browser interactions.
- Use available MCP browser tools rather than writing standalone browser automation scripts.
- Let Copilot interpret natural-language testing instructions and select suitable MCP tools.
- Use browser snapshots to inspect page structure and identify elements.
- Use browser screenshots when visual evidence is required.
- Use browser console and network inspection tools when investigating relevant issues.
- Do not assume a tool succeeded without reviewing its returned result.
- Report the browser actions performed and the observations received.

## 5. QA Execution Guidelines

For each scenario:

1. Identify the scenario and its expected result from the project test documentation.
2. Understand the preconditions and required test data.
3. Navigate to the relevant application page.
4. Execute the scenario using Playwright MCP.
5. Inspect the resulting application state.
6. Compare observed behaviour with the documented expected result.
7. Record the execution outcome and supporting evidence.

### Execution Status

- PASS: Observed behaviour matches the documented expected result.
- FAIL: Observed behaviour does not match the documented expected result.
- BLOCKED: Execution cannot be completed due to an external dependency or application issue.
- NOT RUN: Scenario has not yet been executed.

Do not mark a scenario PASS merely because browser interactions completed successfully.

## 6. Test Data and Security

- Use approved synthetic test data.
- Never hardcode passwords, tokens, or other secrets in project documentation.
- Do not expose personal or confidential information in screenshots or reports.
- Do not create bookings or cancel existing bookings without explicit authorization.
- Use controlled test bookings for booking and cancellation scenarios.
- Avoid unnecessary modifications to application data.

## 7. Evidence and Defect Reporting

For relevant scenarios, capture:
- Scenario ID
- Scenario description
- Execution status
- Actual observed result
- Expected result
- Screenshot or other supporting evidence
- Defect details, if applicable

Keep evidence organised in the project's `evidence/` directory.

Do not invent execution results, screenshots, defects, or application behaviour.

## 8. Project Scope and Limitations

This is an MCP-based AI-assisted testing project.

The following are outside the project scope:
- Traditional Playwright Test automation framework.
- Standalone Playwright test scripts.
- Conventional automated test runners.
- Hardcoded locator-based test suites.
- Treating AI-generated observations as deterministic assertions.

AI-assisted validation must be clearly distinguished from deterministic automated assertions. Review important outcomes and retain supporting evidence.

## 9. Documentation Guidelines

Maintain the existing project documentation and update it when implementation changes occur.

Execution and defect reporting and the final test summary and technical handover will be completed after implementation.

Keep README.md updated with verified project capabilities, configuration steps, execution instructions, and limitations.

## 10. Working Approach

- Work incrementally, one project milestone at a time.
- Prefer reusable instructions over repeated manual prompts.
- Explain important implementation decisions.
- Do not introduce unnecessary technologies or unrelated features.
- Verify each implementation milestone before proceeding.
- Keep the GitHub repository organised and suitable for a professional QA portfolio.