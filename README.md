# AI-BIM Engine

**AI-BIM Engine connects AI agents to AutoCAD, Revit, BricsCAD, DXF and IFC.** It is a local MCP server for Windows: Claude,
Codex (ChatGPT), Cursor, Gemini, VS Code with GitHub Copilot and other MCP clients can read a drawing or model, check
it, and change it through plans you approve first by default.

Website: [aibimengine.com](https://aibimengine.com/en/) · Facts in one page: [aibimengine.com/en/facts](https://aibimengine.com/en/facts/) ·
All tools: [aibimengine.com/en/tools](https://aibimengine.com/en/tools/)

This repository hosts only the Windows downloads and the signed update information the program reads. It contains no
source code.

## What it does

- **Reads** live AutoCAD, BricsCAD and Revit (through a plug-in bridge on localhost), and DXF and IFC files without any
  CAD program. Rooms, walls, doors, levels, annotations, layers, sheets.
- **Shows** the drawing to the agent as pictures, so it can see what it is talking about.
- **Checks** drafting standards (ISO, DE, FR, PL, SK-CZ, UA, UK, US packs), room norms, collisions and annotation overlaps.
- **Changes** the drawing only through a change plan: validate, preview with a before/after picture, approval, apply.
  You choose the mode: Careful (default), Turbo or Autopilot. Every applied plan is in the history and can be rolled back,
  except scripts and purge (undo those with Ctrl+Z in the program).
- **Runs locally.** AI-BIM works on your computer. What your AI agent reads goes to the AI service you use with it.

**Versions:** run live before the release in AutoCAD 2027, Revit 2027 and BricsCAD V25. AutoCAD and Revit 2023-2026 are
built from the same code but have not been run live. AutoCAD 2015-2022 is a pilot.

72 MCP tools (73 with code mode on), 9 agent skills. Full list: [aibimengine.com/en/tools](https://aibimengine.com/en/tools/).

## Download

- **Latest version:** [releases/latest/download/AI-BIM-Windows.zip](https://github.com/Gleb2130/ai-bim-releases/releases/latest/download/AI-BIM-Windows.zip).
  Each release also has the same file named with its version (`AI-BIM-<version>.zip`).
- **Checksum:** the SHA-256 of each ZIP is in the release notes and on the website's download page. In PowerShell:
  `Get-FileHash .\AI-BIM-Windows.zip -Algorithm SHA256`.
- **Requirements:** Windows 10 or 11, 64-bit. AutoCAD (not LT), BricsCAD Pro or higher, or Revit only for live work.

## Connect your agent (about ten minutes)

1. Unpack the ZIP anywhere and start `AI-BIM.exe`. No administrator rights, no Python.
2. On *Install and updates* press **Install**. It adds the AutoCAD, BricsCAD and Revit plug-ins and connects every AI agent it finds:
   Claude Code, Claude Desktop, Codex, Cursor, Windsurf, VS Code (Copilot, Cline, Roo Code, Kilo Code), Gemini CLI,
   Antigravity, opencode, LM Studio, Zed. Restart the agent once.
3. Activate your key on the *License* page. The 14-day trial key is free.
4. In AutoCAD type `AIBIMSTART`; in Revit press *Add-Ins, AI-BIM, AI-BIM Bridge*. DXF and IFC need nothing.
5. Ask your agent: *"Connect to my open drawing and give me an overview."*

Any other MCP client: *Control Center, Settings, Agents* shows the exact lines to add. Step-by-step guide:
[aibimengine.com/en/connect](https://aibimengine.com/en/connect/).

## Price

14-day free trial. EUR 25 per seat per month or EUR 175 per seat per year, excl. VAT.
[aibimengine.com/en/#pricing](https://aibimengine.com/en/#pricing)

## Notes

- **Windows SmartScreen:** the program is not code-signed yet, so Windows may say it protected your PC. Click
  *More info*, then *Run anyway*. Every update the program installs later is checked against its signature first.
- **Updates:** the release `update-info` holds `latest.json`, the signed file the program checks for new versions.
  Do not rely on it directly.
- **Licence:** AI-BIM Engine is proprietary software under its End User License Agreement (`LICENSE` inside the ZIP).
  What the program sends over the network is listed in `PRIVACY.md` inside the ZIP.
- **Support and problem reports:** [aibimengine.com/en/contact](https://aibimengine.com/en/contact/) or hello@aibimengine.com.
