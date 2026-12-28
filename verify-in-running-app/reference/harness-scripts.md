# The harness is in the repository

Read this when: before you write a script for a scratch copy, UI Automation, paging or CRUD checks: the repository already has one.

`Docs/Verification` holds scripts for the above: `ScratchDatabase.ps1`, `UiAutomation.psm1` (`Start-App`, `Find-Name`, `Find-Like`, `Find-Type`, `Wait-Name`, `Invoke-El`, `Select-El`, `Set-Text`, `Assert-That`, `Stop-App`), `Test-AppDialogs.ps1`, `Test-DialogTabs.ps1` (the tabs of the Add New and Edit dialogs of a WinUI3 or Uno app, with `-Expect`), `Test-ApiCrud.ps1`, `Test-WinUI3Paging.ps1`, `Test-AngularVersion.ps1` and a recipe per stack. Run them rather than rewriting the scaffolding. From Git Bash an argument starting with `/` is rewritten into a path: set `MSYS_NO_PATHCONV=1` when calling PowerShell. A scratch copy needs the right to create a database.

Also in `C:\Github\tools`: `uia_dump.ps1` (a first look at a desktop app: its controls, and a few UI Automation steps) and `scratch_clean.py` (removes the scratch projects a run leaves in the temp folder). For a project that signs in through Auth0 see the `auth0-sign-in` skill (a mock tenant, `auth0_mock.py`, and `auth0_desktop_check.py` in `Docs/Verification/Tools`).

## Saved tools for a generated sample over a throwaway SQLite file

`C:\Github\tools` (read its README): `matrix_result.py LOG` (cells and their output folders; `--latest NAME` finds the newest scratch project), `serve_project.py` (the API or Blazor) and `dev_server.py` (Vite or `ng serve`, stopped by port, only `node.exe`), `sqlite_query.py DB "SELECT ..."` (read the rows a click-through wrote, read-only), and `sample_snapshot.py backup|diff` (before and after a `REPLACE=1` regeneration of a sample in `C:\Samples`). `sql_rowcounts.py` (snapshot and diff of row counts of a SQL Server database, `clean --delete` for the rows a test added, to prove they are gone) and `sample_run.py` (regenerate, build, test and `--start` a sample in one command). Use them instead of one-off `netstat`, `taskkill` and `python -c` lines.
