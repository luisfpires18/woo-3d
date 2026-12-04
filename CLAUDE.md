# Project entry point

Weapons of Order (WOO): single-player RPG on Unreal Engine 5.8.4. Public repo `luisfpires18/woo-3d`. Integration branch `master`; one feature branch per approved Issue (convention `woo-<id>-<slug>`); no `main` or `dev`. No CI: build and test locally. Decisions are in `docs/DECISIONS.md`.

## Commands and tools
- Pre-push gate: `.ai/checks.sh` (run by `scripts/gate.py`). It needs `python` (or `py`) and Windows PowerShell on PATH. It does not need Unreal.
- Editor build and launch-check scripts, and fresh-checkout troubleshooting: `docs/BUILD_RUNBOOK.md`.
- Automation tool: `Engine/Build/BatchFiles/RunUAT.bat`. Engine Python: `Engine/Binaries/ThirdParty/Python3/Win64/python.exe` (`PythonScriptPlugin` is under `Plugins/Experimental`). Neither has been run yet.
- Engine: UE 5.8.4 (`Build.version` 5.8.4, CL 58902052, `++UE5+Release-5.8`).
  - LP-VICTUS (initial dev machine, Radeon RX 5500M 4 GB): `D:/Apps/Epic Games/UE_5.8`.
  - UFO-LP (hostname `LP-UFOROG`, Ryzen 7 5800X, 32 GB, RTX 2070 8 GB; benchmark machine, becoming the primary): `F:/Apps/Epic Games/UE_5.8`. Not registered in HKCU/HKLM, so pass `-EngineDir`. Editor build verified with VS 2026 18.11.0, MSVC 14.50.35739, SDK 10.0.22621.0.
  - `HKCU\SOFTWARE\Epic Games\Unreal Engine\Builds` lists source/installed builds.

## Verification levels
Report each level separately. Passing one never proves another.

| Level | Example | Proves |
|---|---|---|
| Compilation | UBT build of the editor target | Code compiles and links |
| Automated tests | `UnrealEditor-Cmd ... -ExecCmds="Automation RunTests ..."` | Tested logic only |
| Runtime check | PIE or `-game` run with logged assertions | Behaviour in a running instance |
| Visual inspection | Screenshots or video | What was seen in the captured scenario |
| Packaged performance | Packaged Windows build, measured FPS/frametime | Performance on the stated hardware only |

Record exact commands, exit codes, test counts, engine version, machine and tested commit.

## Performance target
1080p, 60 FPS in a packaged Windows build on UFO-LP. This is an objective, not a verified result. Report LP-VICTUS measurements as LP-VICTUS results, never as evidence for UFO-LP.

## Prototype scope
500 x 500 m freely explorable Sylvara jungle; Venari Village (8-12 buildings, dirt trails, Sylvaran outpost); one predefined Warrior with a two-handed sword; tab targeting, auto-attack, cooldown-based Heavy Attack, Rage resource; free animated wildlife. Deferred: custom models, full RPG systems (inventory, quests, progression).

## Assets
- Only free assets that are legally usable in a commercial game. Record source, licence and acquisition date of every third-party asset (`THIRD_PARTY_ASSETS.md`, to be added with the first import).
- Claude may automate permitted direct downloads only.
- Unreal binary assets (`.uasset`, `.umap`, source art) go in Git LFS (see `.gitattributes`). Do not commit evidence media to LFS by default.

## Repository rules
- Verify any Unreal automation technique (C++, editor Python, commandlets, `RunUAT`) on this UE 5.8.4 installation before relying on it.
- Anything not run is reported as **not run**, with the reason.
- The repository is public: committing a third-party asset publishes it. Check its licence allows redistribution in source form first. Bulk asset imports need their own Issue. Account-gated Fab acquisitions are the owner's.
- Engine paths are machine-specific (LP-VICTUS and UFO-LP); re-check them on each machine, never copy them blindly.
- woo-rts shares only the workflow; its milestones, tests, tools, paths and evidence do not apply here.
