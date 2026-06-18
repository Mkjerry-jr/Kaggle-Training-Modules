# Day 1

Google Antigravity 2.0 is a standalone, agentic development platform for managing AI agents, transitioning from an IDE-integrated tool to a comprehensive ecosystem featuring a desktop application, IDE, CLI, and SDK. Key functionalities for developers include installing and configuring the software to handle local agents and workspaces on macOS, Windows, and Linux. Read the full tutorial at Google Antigravity.

## Installation:
Installing Antigravity requires downloading the installer, authorizing with a Google account, and selecting a theme. Users can optionally install the Antigravity IDE, with distinct icons for the main application and IDE appearing on most systems, while Linux installs are integrated. For detailed instructions, visit the Google Codelabs.

## Slash Commands:
* /goal : Run until the specific goal is completely finished.
* /schedule : Run an instruction on a redurring schedule or as a one-time timer.
* /browser : Invoke a brower agent for web tasks.
* /grill-me : Interview me to align on a plan

Consider the /browser command. It is an explicit command to launch the browser and ask it to do something. It requires Google Chrome and permission in Google Chrome to start a debugging session.



Eg: [/browser Go to https://news.google.com and get me the top news headline.]

This spawns up a browser sub-agent that attempts to launch a debugging session with Chrome and asks your permission first.

The /schedule command is useful if you'd like to set up recurring or one-off tasks for the agent to execute at fixed intervals or on a schedule (e.g. 9:00 AM on Monday, Wednesday).

##Scheduled Tasks:
Automate recurring reminders or background tasks directly within your projects.
* Go to Schedule > New.
* Define your prompt and interval.
* Click Add Scheduled Task.

Eg: `custom` on `*/20****` Reminder for every 20 mins.

## Model Context Protocol (MCP) Servers:
Antigravity uses the Model Context Protocol (MCP) to connect your agents to external systems like Google Cloud, ensuring your AI remains grounded in your own data and workflows.

### Adding MCP Servers:
* Pre-configured: Go to Settings > Customizations > Add MCP+ to view and install one-click integrations.
* Manual/Remote: Add your server details directly to $HOME/.gemini/config/mcp_config.json.
* Refresh: If you don’t see a newly added server, click Refresh in the Customizations menu.

To use the configured MCP servers, you can ask Antigravity something that requires an MCP server. For example, you can have the cloudrun-mcp server enabled and ask Antigravity the following: Build and deploy a Cloud Run service. This should prompt Antigravity to look for and use the cloudrun-mcp server to configure and deploy a Cloud Run service.

## Understanding Antigravity Artifacts

Artifacts are visual proof of the agent's progress, bridging the "trust gap" between AI actions and your verification.

### Key Artifact Types

* **Task Lists:** The structured, step-by-step plan the agent follows.
* **Implementation Plan:** The technical blueprint for your codebase changes.
* **Walkthrough:** A final summary of completed changes and testing instructions.
* **Support Files:** Includes **Code Diffs** (to review changes), **Screenshots** (before/after UI states), and actual **Source Files** (like `index.js`).

