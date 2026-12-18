---
name: auth0-sign-in
description: Use when working on, regenerating, testing or demoing a CodeGenNew project that signs in through Auth0 (AuthProvider=Auth0), or when ApiAuth or Auth is on and a generated app, API or test suddenly asks for an Auth0 domain. Trigger words - AuthProvider, Auth0Domain, Auth0Audience, Auth0ClientId, Auth0DesktopPort, Auth0__TestSigningKey, VITE_AUTH0_ORIGIN, auth0_mock, PKCE, callback, loopback port, mock tenant, sign-in demo, AuthRoleClaim.
---

# Auth0 sign-in in generated apps (CodeGenNew item 173)

## What it is

`AuthProvider=Auth0` is the **default** whenever `ApiAuth` or `Auth` is on. Exactly one of `Auth0` and `Local` is active, and the setting never turns sign-in on. With Auth0 the API only checks the access token (issuer, audience, signature); the front ends redirect to the Auth0 login page (Authorization Code with PKCE) and finish at `/callback`; WinUI3 and Uno open the system browser and listen on `http://127.0.0.1:<Auth0DesktopPort>/callback`. Tokens stay in memory. Roles and the owner id are claims of the access token named by `AuthRoleClaim` and `AuthOwnerClaim` (an Auth0 custom claim must be a web address, so an Action adds them). `UserTable`, `PasswordResetTable`, `TokenTables`, `TenantTable` and `PermissionTables` are refused with Auth0 (`AuthProviderPlan.Problems`, checked at generation, in the dialog and on the command line).

Where it lives: `ProjectSettings` (the settings), `AuthProviderPlan` and `SignInOverrides` (Core), `API_EssentialJwt`, `PY_EssentialAuth`, `RS_EssentialAuth`, `TSX_`, `TS_`, `BLZ_`, `UNO_EssentialAuth`, `WinUI3_Auth`, `Auth0DesktopCode` (the desktop sign-in text), the Generate all dialog and `GenerateCommand`. The user guide is `Docs/Auth0.md`; the design that shipped is in `spec_completed.md` ("173. Auth0SignIn, the design that was built").

## Traps found while building it

- **A project that used `ApiAuth` before has no `AuthProvider` and now means Auth0**: generation stops asking for the domain. Write `AuthProvider=Local` into its project file (the samples and the settings files of `Docs/Verification/Tools/Matrix` have it) and into the settings of a test.
- **Essentials are written once and kept.** After a template change a regeneration into an existing folder leaves `client.ts`, `App.tsx` and the like as they were: generate into a fresh folder, or use `REPLACE=1` on a sample (back it up first with `sample_snapshot.py`).
- **`dotnet run` takes `ASPNETCORE_ENVIRONMENT` from `launchSettings.json`**, so a test of "refused in production" needs `--no-launch-profile`.
- **`VITE_AUTH0_ORIGIN` must not be set while `npm test` runs**: the generated specs expect `https://<domain>`. Set it only for the dev server.
- **The API accepts the test key only with `APP_ENV=Development`** (unset counts as production) and the same `Auth0__TestSigningKey` the mock signs with. The key goes in the environment of the programs, never in a file.
- **A fake browser must not be awaited** by `openBrowser` in a loopback test: it blocks the listener that has to answer it. Start it and return.
- **Use `TcpListener`, not `HttpListener`**, for the desktop callback: no URL reservation, no administrator right.
- **PowerShell traps**: `continue` inside `switch` leaves the switch, not the loop; `InvokePattern` is not on a ComboBox (use `ExpandCollapse` then `SelectionItem`); a `TextBox` commits on focus loss, so the last box typed into may not count until something else is touched.
- **Python and Rust**: create the virtual environment where it will stay (moving it breaks its launchers, and a `pip` outside it installs into the system Python); `cargo_vs.py` takes the crate folder first.
- **Stopping a background shell that started `ng serve` leaves its node child**: stop dev servers by port (`dev_server.py stop`, `stop_dev_server.py`).

## Trying it without a tenant

`Docs/Verification/Tools/auth0_mock.py` is a stand-in tenant (login page with demo people, token call with the PKCE check, logout, CORS); `auth0_mock_check.py` plays an app against it. React honours `VITE_AUTH0_ORIGIN=http://localhost:<port>`; the other apps have no such switch yet. The CustomerPortal sample has the whole demo: `C:\Samples\CustomerPortalReact\docs\Auth0Demo.md` and `Auth0Demo.ps1` (starts the mock, the API and the front end with a throwaway key; `-Stop` stops them).

Checks that need no tenant: `auth0_desktop_check.py` (the generated `Auth0Desktop.cs` against a fake browser), the generated API tests (they sign with the test key), a scratch API run with `Auth0__TestSigningKey` set in production (must refuse to start), `matrix_check.py` with `--set ApiAuth=true --set Auth=true --set AuthProvider=Auth0 --set Auth0Domain=... --set Auth0Audience=... --set Auth0ClientId=...`, and `compare_with_head.py` with `AuthProvider=Local` (the Local output must not differ from HEAD).

## Not done yet

Nothing has run against a real tenant. Renewal (refresh token or silent sign-in) is not written. See the open item 173 in `spec.md`.

## Related

`verify-in-running-app` (click-through procedure), `codegen-t4-templates` (templates and settings), `react-crud-gotchas`, `angular-crud-gotchas`, `winui3`.
