# GitHub Copilot Instructions for Razorcrest (Continued)

Welcome to the GitHub Copilot instructions for the Razorcrest (Continued) mod for RimWorld! This mod adds the famous Razorcrest spacecraft from the Star Wars TV series "The Mandalorian" to the RimWorld game, allowing players to take flight on bounty hunter adventures across the Rim.

## Mod Overview and Purpose
Razorcrest (Continued) is an update to the original Razorcrest mod, adding the iconic Razorcrest spacecraft to RimWorld. The mod introduces a new research project, the Mandorian Flight, which is part of the SRTS Expanded Tree. The Razorcrest is a powerful transport ship capable of holding up to 8 personnel, carrying 24 bombs, and has excellent accuracy and fuel efficiency.

## Key Features and Systems
- **Personnel Capacity:** 8
- **Bomb Capacity:** 24
- **Accuracy:** Good
- **Speed:** Slow
- **Fuel Capacity:** 1000 uranium
- **Fuel Efficiency:** Good
- **Maximum Payload:** 3500
- **Internal Powerplant:** 1000w

## Coding Patterns and Conventions
The Razorcrest (Continued) mod follows standard RimWorld modding conventions. Key patterns and conventions include:

- **C# Files:** The C# files contain the implementation of various features and behaviors for the Razorcrest spacecraft. For example, `TurretPosOffset.cs`, `Verb_Shoot.cs`, `Verb_LaunchProjectile.cs`, and `ShipWithTurret.cs` contain specific implementations for turret positioning, shooting verbs, launch projectile verbs, and ship-related behaviors.
- **XML Integration:** The mod uses XML files to define game data and configurations. Key XML files include `Research.xml`, `SRTS.xml`, `About.xml`, and translation template files.
- **Harmony Patching:** The mod uses Harmony patching to modify existing RimWorld game code. This allows the mod to add new functionality and behaviors without altering the original game files.

## XML Integration
The Razorcrest (Continued) mod integrates with the RimWorld game through XML files. Key XML files and their purposes include:

- **Research.xml:** Defines the research project `ResearchProjectDef` for Mandorian Flight.
- **SRTS.xml:** Defines various ThingDefs for the Razorcrest spacecraft, including `shipDef`, `ThingDef`, `TransportShipDef`, `turretGunDef`, and `worldObjectDef`.
- **About.xml:** Contains metadata about the mod, including dependencies.

## Harmony Patching
The Razorcrest (Continued) mod uses Harmony patching to modify existing RimWorld game code. Key Harmony patches and their purposes include:

- **TurretPosOffset.cs:** Contains a Harmony patch to adjust turret positioning.
- **Verb_Shoot.cs:** Contains a Harmony patch to modify shooting behavior.
- **Verb_LaunchProjectile.cs:** Contains a Harmony patch to modify projectile launch behavior.
- **ShipWithTurret.cs:** Contains a Harmony patch to modify ship-related behaviors.

## Suggestions for Copilot
When using GitHub Copilot for the Razorcrest (Continued) mod, consider the following suggestions:

- **C# Files:** When working with C# files, focus on implementing specific behaviors and features for the Razorcrest spacecraft. Use existing patterns and conventions as a reference.
- **XML Integration:** When working with XML files, ensure that the XML data is correctly formatted and adheres to the RimWorld modding conventions. Use existing XML files as a reference.
- **Harmony Patching:** When using Harmony patching, focus on modifying existing game code in a non-intrusive manner. Use existing Harmony patches as a reference.

## Conclusion
The Razorcrest (Continued) mod is an exciting addition to the RimWorld game, introducing the iconic Razorcrest spacecraft for bounty hunter adventures. By following the coding patterns and conventions outlined in this guide, you can effectively use GitHub Copilot to develop and maintain the mod.

For more information, please visit the [Razorcrest (Continued) GitHub repository](https://github.com/m-li-e/Razorcrest).

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Temporary files

- Do not create temporary files, build output, test artifacts, or Copilot session
  folders inside the mod root.
- Store temporary artifacts under `%USERPROFILE%\CopilotTemp\[modname]`.
- Direct build and test output there as well, without changing project settings.
- Clean up task-specific temporary artifacts when finished.

## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- Use SonarQubeMCP to query SonarQube issues and quality gates for this project before addressing SonarQube findings.
- Use RimworldMCP to inspect RimWorld logs, exceptions, loaded mods, and game definitions when relevant.
- Use ModIssuesMCP's `get_mod_issues` tool to retrieve this mod's Trello issues when requested. Pass the absolute mod root containing `About\About.xml` as `mod_path`, not the `Source` folder; if unsure, ask the user. Check the freshness metadata; cached issues may not be current.
- MCP tools may require enabling or approval in Visual Studio. Report unavailable tools or errors rather than guessing results.

