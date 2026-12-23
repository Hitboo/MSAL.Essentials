# Changelog<!-- omit from toc -->

All notable changes to this project will be documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Table of contents<!-- omit from toc -->

- [\[1.5.3\] - 2026-12-23](#153---2026-12-23)
  - [Changed](#changed)
- [\[1.5.2\] - 2026-12-19](#152---2026-12-19)
  - [Changed](#changed-1)
- [\[1.5.1\] - 2026-12-02](#151---2026-12-02)
  - [TL;DR](#tldr)
  - [Changed](#changed-2)
- [\[1.5.0\] - 2026-11-23](#150---2026-11-23)
  - [TL;DR](#tldr-1)
  - [Added](#added)
  - [Changed](#changed-3)
- [\[1.4.0\] - 2026-11-16](#140---2026-11-16)
  - [TL;DR](#tldr-2)
  - [Added](#added-1)
- [\[1.3.1\] - 2026-11-10](#131---2026-11-10)
  - [Added](#added-2)
  - [Changed](#changed-4)
- [\[1.3.0\] - 2026-11-08](#130---2026-11-08)
  - [TL;DR](#tldr-3)
  - [Added](#added-3)
- [\[1.2.2\] - 2026-11-04](#122---2026-11-04)
  - [Changed](#changed-5)
- [\[1.2.1\] - 2026-11-02](#121---2026-11-02)
  - [TL;DR](#tldr-4)
  - [Added](#added-4)
  - [Fixed](#fixed)
- [\[1.2.0\] - 2026-10-24](#120---2026-10-24)
  - [TL;DR](#tldr-5)
  - [Added](#added-5)
  - [Changed](#changed-6)
- [\[1.1.1\] - 2026-10-23](#111---2026-10-23)
  - [Changed](#changed-7)
- [\[1.1.0\] - 2026-10-20](#110---2026-10-20)
  - [TL;DR](#tldr-6)
  - [Added](#added-6)
  - [Fixed](#fixed-1)
- [\[1.0.0\] - 2026-10-16](#100---2026-10-16)
  - [TL;DR](#tldr-7)
  - [Added](#added-7)

## [1.5.3] - 2026-12-23

### Changed

- Bundled MSAL.NET (`Microsoft.Identity.Client`) updated from 4.93.0 to 4.94.0 in `src/lib` for Windows PowerShell 5.1 (`net472`) and PowerShell 7 (`netstandard2.0`), as proposed by the dependency check (issue #28).
  - 4.94.0 has a new direct dependency, `Microsoft.Bcl.Cryptography` 10.0.16, which is now bundled in both folders.
  - Updated dependencies in both folders: `System.Formats.Asn1` 8.0.1 → 10.0.16, `System.Buffers` 4.5.1 → 4.6.1, `System.Memory` 4.5.5 → 4.6.3, `System.Numerics.Vectors` 4.5.0 → 4.6.1, `System.Runtime.CompilerServices.Unsafe` 6.0.0 → 6.1.2.
  - `System.ValueTuple.dll` is no longer in `net472`: the 4.6.2 package has no DLL for .NET Framework 4.7.2, because the tuple types are part of the framework.
  - All versions and hashes are pinned in `dependencies.json`. No changes to the module's commands or parameters.
- `THIRD-PARTY-NOTICES.md` lists `Microsoft.Bcl.Cryptography`, drops `System.ValueTuple`, and now also lists `System.Security.Cryptography.Cng`, which was already bundled for PowerShell 7 but missing from the notices.
- `docs/notes/Microsoft.Identity.Client-dependency.md` describes 4.94.0 and its new dependencies.

## [1.5.2] - 2026-12-19

### Changed

- Bundled MSAL.NET (`Microsoft.Identity.Client`) updated from 4.92.0 to 4.93.0 in `src/lib` for Windows PowerShell 5.1 (`net472`) and PowerShell 7 (`netstandard2.0`), as proposed by the dependency check (issue #26).
  - Only `Microsoft.Identity.Client.dll` changed. The dependencies of both targets are unchanged and still pinned in `dependencies.json`.
  - No changes to the module's commands or parameters.
- `docs/notes/Microsoft.Identity.Client-dependency.md` names 4.93.0 as the bundled MSAL.NET version. Its direct dependencies are the same as in 4.92.0.

## [1.5.1] - 2026-12-02

### TL;DR

- Documentation only, no change in the module's behavior.
- The WAM broker (Windows sign-in broker) is not supported: the package it needs, `Microsoft.Identity.Client.NativeInterop`, has been under license terms that forbid redistribution since version 0.20.6 ([MSAL.NET issue #6118](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/issues/6118)). It might be added once that package is MIT licensed again.
- The dependency note names MSAL.NET 4.92.0, the version bundled since 1.5.0.

### Changed

- **Documentation**
  - `docs/notes/Microsoft.Identity.Client-dependency.md` names 4.92.0 as the current MSAL.NET version, the one bundled in `src/lib`, instead of 4.90.1. Its direct dependencies are unchanged.
  - The README and `docs/notes/Auth-Types.md` say that the WAM broker is not supported. Its native part, `Microsoft.Identity.Client.NativeInterop`, has been under proprietary license terms that forbid redistribution since version 0.20.6 ([MSAL.NET issue #6118](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/issues/6118)). WAM might be added once that package is available under the MIT License again.

## [1.5.0] - 2026-11-23

### TL;DR

- Workload identity federation: `Connect-MsalEssentials -FederatedToken` (alias `-ClientAssertion`) or `-FederatedTokenFile` signs in as the app with a token that another platform issued to the running job (GitHub Actions, Azure DevOps, Kubernetes, another cloud). No certificate or secret is stored.
- The connection is an `Application` connection, so `Get-MsalEssentialsToken` renews it and `Disconnect-MsalEssentials` clears it. A token file is read again for every new token; a token string is reused, so renewal fails once it has expired.
- New example page for GitHub Actions and Kubernetes, and hints for the usual federation errors (`AADSTS70021`, `700211`-`700213`, `700024`, `50027`).
- Tested against a real tenant in Windows PowerShell 5.1 and PowerShell 7, with an Azure VM's managed identity as the token issuer.
- Internal: the parameter set `switch` statements throw on an unknown set. No change in behavior.

### Added

- **Workload identity federation (application sign-in without a secret)**
  - `Connect-MsalEssentials -FederatedToken` (alias `-ClientAssertion`) signs in as the app itself with a token that another platform issued to the running job (GitHub Actions, Azure DevOps, Kubernetes, another cloud). A federated credential on the app registration must trust the token's issuer, subject and audience. No certificate or secret is stored.
  - `Connect-MsalEssentials -FederatedTokenFile` takes the path of a token file instead, such as `AZURE_FEDERATED_TOKEN_FILE` on Kubernetes. The file is read again for every new token, so the connection keeps renewing when the platform replaces the file.
  - Both take `-TenantId`, `-ClientId` and `-Scopes` (one `/.default` scope) and create an `Application` connection, so `Get-MsalEssentialsToken` renews it and `Disconnect-MsalEssentials` clears it as after a certificate or secret sign-in. A token passed with `-FederatedToken` is reused for renewal, so renewal fails once that token has expired: connect again with a new one.
  - The private helper `Get-MsalEssentialsApplicationToken` takes `-FederatedToken` and `-FederatedTokenFile` and passes them to MSAL as the client assertion. The token file is read by a small C# class, compiled on first use, because MSAL may ask for the assertion on a thread without a PowerShell runspace. New hints for `AADSTS70021` (no matching federated credential, or not active yet), `AADSTS700211`/`700212`/`700213` (issuer, audience or subject don't match), `AADSTS700024` (expired federated token) and `AADSTS50027` (not a valid JWT). A missing, unreadable or empty token file fails with `MsalEssentials.AppConfiguration`.
- **Tests**
  - Unit tests for federated connections with a mocked helper (`tests/2-unit/08-FederatedTokenConnection.Tests.ps1`), and for the helper with simulated MSAL errors and a real token file (`tests/2-unit/09-FederatedTokenHelper.Tests.ps1`).
  - Integration tests against a real tenant (`tests/3-integration/06-FederatedTokenSignIn.Tests.ps1`), skipped unless `MSAL_TEST_WIF_TENANT_ID`, `MSAL_TEST_WIF_CLIENT_ID` and `MSAL_TEST_MI_USER_ASSIGNED_CLIENT_ID` are set. They run on an Azure VM, whose user-assigned managed identity issues the federated token for an app registration that trusts it, and cover `-FederatedToken`, `-FederatedTokenFile` with a real renewal, a token with the wrong audience, a missing token file and disconnect.
- **Documentation**
  - New example [Application sign-in with workload identity federation](docs/examples/Application-WorkloadIdentityFederation.md): the federated credential for GitHub Actions and Kubernetes, a GitHub Actions workflow that gets the job's OIDC token and lists users from Microsoft Graph, the token file variant and the common errors.
  - The README explains the setup under **App registration**, and `docs/notes/Auth-Types.md` marks workload identity federation as done.

### Changed

- `Get-MsalEssentialsApplicationToken` picks the credential (certificate, secret, federated token or token file) with a `switch` on the parameter set instead of an `if`/`elseif` chain, and throws on an unknown parameter set instead of falling through to the secret. No change in behavior.
- `Connect-MsalEssentials` throws on an unknown parameter set in both of its `switch` statements, so a new parameter set without its own branch fails at once with a clear message instead of later with "no access token was returned" or a missing credential. No change in behavior for the existing parameter sets.

## [1.4.0] - 2026-11-16

### TL;DR

- Device code sign-in: `Connect-MsalEssentials -UseDeviceCode` signs in as a user by entering a code on any device. It is there for compatibility only and not recommended: device codes are used for phishing, and many tenants block the flow with Conditional Access.
- The code is shown in the console and copied to the clipboard; `Get-MsalEssentialsToken` renews the connection silently, as after a browser sign-in.
- The README shows which sign-in needs **Allow public client flows** (only the device code).
- Tested against a real tenant in Windows PowerShell 5.1 and PowerShell 7, also on a WPF UI thread.

### Added

- **Device code sign-in (not recommended, for compatibility only)**
  - `Connect-MsalEssentials -UseDeviceCode` (alias `-DeviceCode`, as in `Connect-MgGraph`) signs in as a user with a device code: you open the page from the message on any device, enter the code and sign in there.
    - Takes `-TenantId`, `-ClientId`, `-Scopes` and `-TimeoutSeconds` (default 300 seconds, at most 900, the usual lifetime of a device code). No redirect URI is needed, but the app registration needs **Allow public client flows**.
    - The connection is `Delegated`, so `Get-MsalEssentialsToken` renews it silently (no new device code) and `Disconnect-MsalEssentials` clears it, as after a browser sign-in.
    - Not recommended: device codes are a common phishing method, and Microsoft recommends blocking the device code flow wherever possible, so many tenants block it with Conditional Access. The help says so.
  - New private helper `Get-MsalEssentialsDelegatedTokenDeviceCode`: gets a delegated token with the device code flow and maps MSAL errors to `MsalEssentials.*` errors with hints, for example `AADSTS7000218` (public client flows not allowed) to `MsalEssentials.AppConfiguration`, `AADSTS53003` (blocked by Conditional Access) to `MsalEssentials.ConditionalAccess`, a declined sign-in to `MsalEssentials.Cancelled` and an expired code to `MsalEssentials.Timeout`.
  - New private helper `Wait-MsalEssentialsDeviceCodeTask`: shows the device code message with `Write-Host`, copies the code to the clipboard where one is available, and waits for the sign-in without deadlocking a UI thread. The MSAL callback is a small C# class, compiled on first use, because MSAL calls it on a thread without a PowerShell runspace.
- **Tests**
  - Unit tests for device code connections with a mocked helper (`tests/2-unit/06-DeviceCodeConnection.Tests.ps1`), and for the device code helpers with simulated MSAL errors and tasks (`tests/2-unit/07-DeviceCodeHelper.Tests.ps1`). The UI-thread unit tests (`03-UiThreadDeadlock.Tests.ps1`) also cover `Wait-MsalEssentialsDeviceCodeTask`.
  - Interactive integration tests against a real tenant, skipped unless `MSAL_TEST_TENANT_ID` is set: `tests/3-integration/05-DeviceCodeSignIn.Tests.ps1` covers the timeout, a declined sign-in, an app without public client flows (`AADSTS7000218`, with `MSAL_TEST_CLIENT_ID_NO_LOCALHOST`), the sign-in, renewal and disconnect. The WPF Dispatcher test (`03-UiThreadDeadlock.Tests.ps1`) now runs its Connect > Disconnect > Connect sequence with `-UseDeviceCode` too, and shows the child's output while it runs.
  - The UI-thread source test now also allows `Wait-MsalEssentialsDeviceCodeTask`, which clears the SynchronizationContext the same way as `Wait-MsalEssentialsTask`.
- **Documentation**
  - New example [Delegated sign-in with a device code](/docs/examples/Delegated-DeviceCode.md), with a warning about phishing and Conditional Access.
  - README: a table under App registration that shows which sign-in needs **Allow public client flows** (only the device code; the browser sign-in doesn't, and application sign-in must not have it), device code setup (with the same warning), the example under How to use it, `-UseDeviceCode` under Commands and Troubleshooting.
  - `docs/notes/Auth-Types.md`: device code flow listed under "In MSAL.Essentials" as compatibility only.

## [1.3.1] - 2026-11-10

### Added

- **Documentation**
  - New example [Managed identity sign-in](/docs/examples/ManagedIdentity.md): signs in with the system-assigned or a user-assigned managed identity and lists users from Microsoft Graph.
  - New example [Grant Microsoft Graph permissions to a managed identity](/docs/examples/Grant-ManagedIdentityGraphPermission.md): grants the application permission `User.Read.All` to a managed identity with the Microsoft Graph API, signed in through MSAL.Essentials. The portal can't do this, because a managed identity has no app registration.
  - README: managed identity setup under App registration, both examples under How to use it, `-ManagedIdentity` under Commands and `MsalEssentials.ManagedIdentityUnavailable` under Troubleshooting.

### Changed

- **Release workflow**
  - A release now checks the bundled libraries for known vulnerabilities before it builds the package (`build/Test-MsalLibDependencies.ps1`, the same check as the weekly dependency check). A finding of severity Moderate or higher, or an audit that could not run, stops the release. A newer MSAL.NET version does not.

## [1.3.0] - 2026-11-08

### TL;DR

- Managed identity: `Connect-MsalEssentials -ManagedIdentity` signs in as the Azure resource the code runs on, with its system-assigned identity or, with `-ClientId`, a user-assigned one. No secret, certificate or browser is needed.
- `Get-MsalEssentialsToken` renews managed identity tokens too.
- Tested on an Azure VM in Windows PowerShell 5.1 and PowerShell 7.

### Added

- **Managed identity sign-in**
  - `Connect-MsalEssentials -ManagedIdentity` signs in as the managed identity of the Azure resource the code runs on (Azure VM, App Service, Azure Functions, Azure Arc-enabled server, ...). No tenant, secret, certificate or browser is needed.
    - Without `-ClientId` the system-assigned identity is used, with `-ClientId` the user-assigned identity with that client ID.
    - `-Identity` is accepted as an alias, as in `Connect-AzAccount` and `Connect-MgGraph`.
    - `-Scopes` takes exactly one scope that ends with `/.default`, like the application sign-in.
    - On a computer without a managed identity it fails with `MsalEssentials.ManagedIdentityUnavailable` and a hint. A user-assigned identity that is not assigned to the resource fails with `MsalEssentials.AppConfiguration`.
  - `Get-MsalEssentialsToken` renews a managed identity token by asking the endpoint for a new one.
  - The connection shows `AuthenticationType` `ManagedIdentity`, no `TenantId` (MSAL only reports a placeholder) and the client ID of a user-assigned identity.
  - New private helper `Get-MsalEssentialsManagedIdentityToken`: gets the token for a system- or user-assigned managed identity and maps MSAL errors to `MsalEssentials.*` errors with hints, including the managed identity source (`Imds`, `AppService`, ...).
  - `-TenantId` and `-ClientId` of `Connect-MsalEssentials` now belong to the parameter sets that need them, so they are no longer accepted with `-ManagedIdentity` (`-TenantId`) or are optional there (`-ClientId`). Existing calls are unchanged.
- **Tests**
  - Unit tests for managed identity connections with a mocked helper (`tests/2-unit/04-ManagedIdentityConnection.Tests.ps1`).
  - Tests of the helper with the real MSAL library against simulated App Service and IMDS managed identity endpoints on localhost (`tests/2-unit/05-ManagedIdentityEndpoint.Tests.ps1`).
  - Integration tests to run on an Azure VM with a system- and a user-assigned identity (`tests/3-integration/04-ManagedIdentitySignIn.Tests.ps1`).
- **Documentation**
  - New note [`Auth-Types.md`](/docs/notes/Auth-Types.md): a beginner's guide to the Microsoft Entra ID sign-in types (service principal with a secret or certificate, managed identity, workload identity federation, interactive sign-in, WAM broker). For each type it explains where to use it and links the Microsoft Learn pages to set it up. It also lists the abbreviations used and which types the module supports today.

## [1.2.2] - 2026-11-04

### Changed

- Bundled MSAL.NET (`Microsoft.Identity.Client`) updated from 4.91.1 to 4.92.0 in `src/lib` for Windows PowerShell 5.1 (`net472`) and PowerShell 7 (`netstandard2.0`), as proposed by the dependency check (issue #19).
  - The dependencies of both targets are unchanged and still pinned in `dependencies.json`.
  - No changes to the module's commands or parameters.

## [1.2.1] - 2026-11-02

### TL;DR

- Fixed: the second `Connect-MsalEssentials` (Connect > Disconnect > Connect) no longer freezes when the module runs on a UI thread, such as a WPF or WinForms app (issue #16). The console was not affected.
- All waits on MSAL now go through the new private function `Wait-MsalEssentialsTask`.
- New unit and integration tests for this case. No changes to commands, parameters or output.

### Added

- **Functions**
  - New private function `Wait-MsalEssentialsTask`: waits on an MSAL task without the calling thread's `SynchronizationContext`, so MSAL can't post its continuation back to a blocked UI thread (WPF Dispatcher, WinForms). It replaces `.GetAwaiter().GetResult()` for waits on a UI thread (issue #16).
- **Documentation**
  - README, "Also good to know": the module works on a UI thread (WPF, WinForms), but that thread is blocked while an interactive sign-in runs.
- **Tests**
  - Unit tests for the UI thread deadlock (`2-unit/03-UiThreadDeadlock.Tests.ps1`), without a tenant, browser or network: `Wait-MsalEssentialsTask` itself, a real MSAL system browser sign-in on a simulated UI thread, Connect > Disconnect > Connect through the commands, and a source check that every MSAL wait uses `Wait-MsalEssentialsTask`.
  - Integration test for the same sequence (`3-integration/03-UiThreadDeadlock.Tests.ps1`) on a real WPF Dispatcher against a real tenant. It runs in a child process (`probes/Invoke-DispatcherSequence.ps1`) with a watchdog and reports each step, so a deadlock fails the test instead of hanging the run. Skipped unless `MSAL_TEST_TENANT_ID` is set.

### Fixed

- `Connect-MsalEssentials` no longer freezes on the second delegated sign-in (Connect > Disconnect > Connect) when it runs on a UI thread, such as a WPF Dispatcher or a WinForms app (issue #16). The console host was not affected.
  - Cause: MSAL's system browser sign-in posts its continuation back to the calling thread's `SynchronizationContext`, which was blocked in `.GetAwaiter().GetResult()`. The first sign-in in a process escaped this because of MSAL's instance discovery request; from the second one on, the UI thread deadlocked.
  - All waits on MSAL now go through `Wait-MsalEssentialsTask`: the interactive and application sign-in, the silent renewal in `Get-MsalEssentialsToken`, and the account removal in `Disconnect-MsalEssentials`. Only the interactive sign-in was affected; the others are covered as a precaution.
  - While a sign-in runs, the UI thread is still blocked until it completes or `-TimeoutSeconds` elapses.

## [1.2.0] - 2026-10-24

### TL;DR

- Application permissions: `Connect-MsalEssentials` can now sign in as the app itself with a certificate (`-Certificate`) or a client secret (`-ClientSecret`).
- `Get-MsalEssentialsToken` renews application tokens too.
- The parameter `-ClientID` is now spelled `-ClientId`. PowerShell ignores the letter case, so existing calls keep working.

### Added

- **Functions**
  - New parameter sets `AppCertificate` and `AppSecret` on `Connect-MsalEssentials` (client credentials flow).
    - `-Certificate` takes an `X509Certificate2` with a private key. A certificate without a private key is rejected.
    - `-ClientSecret` takes a `SecureString`.
    - `-Scopes` must be one scope that ends with `/.default`. The delegated-only parameters (`-RedirectUri`, `-TimeoutSeconds`, `-LoginHintUpn`) are not available in these sets.
    - The connection has `AuthenticationType` `Application` and no `Username`.
  - `Get-MsalEssentialsToken` renews an `Application` connection by requesting a new token with the same certificate or secret. There is no refresh token in this flow.
  - New private function `Get-MsalEssentialsApplicationToken`: gets an application token (client credentials flow) with a certificate or a client secret through MSAL. Used by `Connect-MsalEssentials`.
    - Failures become terminating errors with an `MsalEssentials.<Category>` error ID, a hint and the technical details in `TargetObject`, with hints for typical app errors (wrong or expired secret, certificate not uploaded, public client flows enabled, unknown tenant).
- **Tests**
  - Unit tests for application permissions (`02-ApplicationConnection.Tests.ps1`): both parameter sets, scope handling, private key check, rejected credentials (wrong secret, certificate not uploaded, app without credentials), renewal (forced refresh, scopes, failure with a valid or expired token) and `Disconnect-MsalEssentials`.
  - Integration tests for application permissions (`02-ApplicationSignIn.Tests.ps1`) against a real tenant, without a browser: the same checks as the unit tests with real tokens, including the AADSTS codes of rejected credentials and a real renewal. Each part runs only when its app registration is configured (`MSAL_TEST_APP_SECRET_CLIENT_ID` / `MSAL_TEST_APP_SECRET`, `MSAL_TEST_APP_CERT_CLIENT_ID` / `MSAL_TEST_APP_CERT_THUMBPRINT`, `MSAL_TEST_APP_NO_CREDENTIALS_CLIENT_ID`, see the header of the file).
- **Documentation**
  - README: app registration steps for application permissions, in the same form as the delegated ones.
  - README: "How to use it" now links to one complete example per sign-in type in [`docs/examples`](/docs/examples):
    - [`Delegated-SystemBrowser.md`](/docs/examples/Delegated-SystemBrowser.md) (moved from the README)
    - [`Application-Certificate.md`](/docs/examples/Application-Certificate.md)
    - [`Application-ClientSecret.md`](/docs/examples/Application-ClientSecret.md)
    - [`Create-TestCertificate.md`](/docs/examples/Create-TestCertificate.md): a self-signed certificate for testing
  - New note [`ClientSecret-REST-Standalone.md`](/docs/notes/ClientSecret-REST-Standalone.md): minimal standalone example of the client secret flow with plain REST (no MSAL), followed by a Microsoft Graph request to `beta/users`.

### Changed

- Parameter `-ClientID` renamed to `-ClientId` (PascalCase, consistent with the `ClientId` property of the connection). Calls with `-ClientID` still work, because PowerShell parameter names are not case-sensitive.
- `Get-MsalEssentialsToken`: the default of `-RefreshBeforeExpiryMinutes` is now 5 instead of 15, the same margin MSAL uses for its own token cache. Renewing less often means fewer token requests, which identity providers throttle when there are too many. Pass `-RefreshBeforeExpiryMinutes 15` to keep the old behavior.
- The stored connection keeps the MSAL client in one `ClientApplication` key instead of one key per client type. Internal only: no change to commands, parameters or output.

## [1.1.1] - 2026-10-23

### Changed

- Bundled MSAL.NET (`Microsoft.Identity.Client`) updated from 4.90.1 to 4.91.1 in `src/lib` for Windows PowerShell 5.1 (`net472`) and PowerShell 7 (`netstandard2.0`), as proposed by the dependency check (issue #12).
  - The dependencies of both targets are unchanged and still pinned in `dependencies.json`.
  - No changes to the module's commands or parameters.

## [1.1.0] - 2026-10-20

### TL;DR

- New optional parameter `-LoginHintUpn` for `Connect-MsalEssentials` to pre-fill the username in the browser.
- Fix: `Disconnect-MsalEssentials` no longer writes `VoidTaskResult` to the pipeline.
- Unit and integration tests for the login hint.
- Weekly dependency check for the bundled MSAL libraries (workflow and `Test-MsalLibDependencies.ps1`).
- The 1.0.0 entry below now also lists release workflow details that were missing.

### Added

- **Functions**
  - New parameter `LoginHintUpn` on `Connect-MsalEssentials` and `Get-MsalEssentialsDelegatedTokenSystemBrowser`. It pre-fills the username/email field in the browser with a user principal name (UPN).
    - It is only a hint, not a guarantee: the user can still change it or sign in with a different account.
    - Useful for guest sign-ins, where it points to the right account in the target tenant, and to save users from typing their address.
    - With a hint, the sign-in uses the `NoPrompt` behavior: if the browser already has a session for that account, sign-in can complete without asking for credentials. The hint is only shown as pre-filled when the browser has no signed-in session; otherwise Entra ID uses the session (or its account picker) and the hint does not appear.
    - The value must look like a UPN (`name@domain.tld`).
- **Tests**
  - Unit tests: `-LoginHintUpn` is passed on to the sign-in only when given, invalid values (no `@`, no user name, no domain, no domain dot, two `@`, a space, empty, `$null`) are rejected, and `Disconnect-MsalEssentials` writes nothing to the pipeline.
  - Integration tests:
    - Sign-in with a login hint against a real tenant. It runs only when `MSAL_TEST_LOGIN_HINT_UPN` is set (see the header of `tests/3-integration/01-SignIn.Tests.ps1`).
    - A hard-coded hint (`user@hitboo.test`) must not sign in by itself: it ends as `MsalEssentials.Timeout` and stores no connection, which confirms nothing is pre-authenticated.
    - An invalid, empty or `$null` hint is rejected before a browser opens.
- **Build**
  - `build/Test-MsalLibDependencies.ps1` checks the libraries bundled in `src/lib` for known vulnerabilities (NuGet audit, transitive packages included) and for a newer `Microsoft.Identity.Client` release on nuget.org, without changing anything. Updating is still done with `Update-MsalLibDependencies.ps1`.
- **Workflow**
  - `.github/workflows/dependency-check.yml` runs the check above every Monday and on demand. A vulnerability of severity Moderate or higher (or an audit that could not run) fails the run; a newer MSAL.NET opens (and later closes) an issue labeled `msal-update`.

### Fixed

- `Disconnect-MsalEssentials` no longer writes `System.Threading.Tasks.VoidTaskResult` to the pipeline when it removes the cached accounts.

## [1.0.0] - 2026-10-16

### TL;DR

- Initial release with minimal capabilities to get started.
- No application or managed identity auth flows yet.
- Documentation
- **Added Functions**
  - Connect-MsalEssentials
  - Get-MsalEssentialsToken
  - Disconnect-MsalEssential
- **Added Helper functions**
  - ConvertTo-MsalEssentialsConnection
  - Get-MsalEssentialsDelegatedTokenSystemBrowser
- Bundled MSAL libraries + function Update-MsalLibDependencies.ps1
- Pester testfiles
- Release builder and workflow ci

### Added

- **Functions (public)**
  - `Connect-MsalEssentials`: signs in as the current user through the system's default browser (delegated rights) and keeps the connection in module scope for the PowerShell session. Nothing is written to disk.
    - `-PassThru` returns the connection: `AuthenticationType`, `TenantId`, `ClientId`, `Username`, `Scopes`, `ExpiresOn` and `AccessToken`, plus a `CreateAuthorizationHeader()` method. The token is hidden from the default console display.
    - `-RedirectUri` is passed on to the sign-in, so the default and the validation live in one place.
    - Parameter sets are prepared for future app (certificate, token) and managed identity connections.
  - `Get-MsalEssentialsToken`: returns the connection with a valid token. A token that expires within `-RefreshBeforeExpiryMinutes` (default 15) is renewed silently, without opening a browser.
    - It never signs in by itself. Without a connection, or when the token has expired and cannot be renewed silently, it fails and asks you to run `Connect-MsalEssentials`.
    - If renewal fails but the current token is still valid, the current token is returned together with a warning.
  - `Disconnect-MsalEssentials`: clears the accounts and tokens from the MSAL client's cache and removes the stored connection. It shows a hint to remove variables that still hold the token.
- **Helper functions (private)**
  - `Get-MsalEssentialsDelegatedTokenSystemBrowser`: interactive delegated sign-in through the system browser, using a loopback redirect URI (default `http://localhost`).
    - `-TimeoutSeconds` (default 120, range 1 to 3600) stops waiting for a sign-in that never completes.
    - `-RedirectUri` (default `http://localhost`) sets the redirect URI MSAL listens on, for example a fixed port such as `http://localhost:1234`. It must be well-formed and absolute, and it must be registered on the app registration under *Mobile and desktop applications*. Entra ID ignores the port when matching a localhost URI, but the path must match exactly, including letter case. Only loopback addresses work with the system browser.
    - `-ApplicationReference` hands back the MSAL client so the token can be renewed silently later.
  - `ConvertTo-MsalEssentialsConnection`: builds the `MsalEssentials.Connection` object returned by `Connect-MsalEssentials -PassThru` and `Get-MsalEssentialsToken`, so both commands return the same object.
    - The object holds only strings, a string array and a date, so it is safe to print, unlike the full MSAL `AuthenticationResult`.
    - Values are read from the session's current token, so they stay correct after a silent renewal.
    - `AccessToken` is hidden from the default console display but stays a normal property. `Format-List *`, `ConvertTo-Json` and `Export-Clixml` still include it.
- **Error handling for delegated sign-in** (system browser), raised by `Get-MsalEssentialsDelegatedTokenSystemBrowser` and passed through unchanged by `Connect-MsalEssentials`. Errors are terminating errors with a friendly message, a hint for known Entra ID error codes (redirect URI, consent, Conditional Access and others), and a stable `FullyQualifiedErrorId`:
  - `MsalEssentials.Timeout`
  - `MsalEssentials.Cancelled`
  - `MsalEssentials.AppConfiguration`
  - `MsalEssentials.Unauthorized`
  - `MsalEssentials.ConditionalAccess`
  - `MsalEssentials.Authentication`
  - **In most cases a failed sign-in surfaces as `MsalEssentials.Timeout`.** Entra ID shows many errors (for example a redirect URI that is not registered, or a Conditional Access block) on its own page in the browser and does not send them back to PowerShell, so MSAL keeps waiting until the timeout. The timeout message lists the usual causes, but the actual error and its AADSTS code are only visible on the page in the browser. The other categories apply when Entra ID does return the error, for example a declined consent or a claims challenge.
  - `$_.Exception` is still the original MSAL exception and `$_.TargetObject` carries `Category`, `AadstsCode`, `ErrorCode`, `CorrelationId` and `Claims`.
  - The connection commands add `MsalEssentials.NotConnected`, `MsalEssentials.ReconnectRequired`, `MsalEssentials.RenewalNotSupported` and `MsalEssentials.NoToken`.
  - A redirect URI that MSAL rejects as not being a loopback address is reported as `MsalEssentials.AppConfiguration`, with a hint to use a loopback address.
  - The redirect URI hints name the URI that was actually used, so they tell you exactly what to register on the app.
- **Bundled MSAL libraries** in `src/lib` for Windows PowerShell 5.1 (`net472`) and PowerShell 7 (`netstandard2.0`): `Microsoft.Identity.Client` 4.90.1 and its dependencies, with the versions pinned in `dependencies.json`.
  - `build/Update-MsalLibDependencies.ps1` updates the bundled libraries and checks that the references between the DLLs match.
- **Tests** (Pester 6.2.0 or later) and the runner `tests/Start-Test.ps1`:
  - `Start-Test.ps1` makes sure Pester 6.2.0 or later is loaded and supports `-TestsPath`, `-Verbosity` (default `Detailed`) and `-AllEditions` (runs the suite under Windows PowerShell 5.1 and PowerShell 7).
  - A check that the required Pester version is loaded.
  - Library versions: each package in `dependencies.json` is present in `lib` at the pinned version.
  - Module import: files exist, the manifest is valid, the module imports without errors or warnings in the current session and in a fresh process of the same PowerShell edition, and the expected commands are exported.
  - A probe run in a clean process that imports the module twice with `-Force`, builds an MSAL client and starts a cancelled sign-in, to catch missing or mismatched dependencies without opening a browser.
  - Simulated connection tests: `Connect-MsalEssentials`, `Get-MsalEssentialsToken` (including silent renewal) and `Disconnect-MsalEssentials`, with their error cases (not connected, nothing to renew, sign-in failed). These tests **do not sign in**. The sign-in helper is mocked and the MSAL client is replaced by a fake, so they only check the module's own logic: when a token is renewed, which error is raised, and what is kept or cleared. They do not prove that a real sign-in, a real silent renewal or the Entra ID error handling work.
  - Real Entra ID integration tests: `Connect-MsalEssentials`, `Get-MsalEssentialsToken` (including real silent renewal) and `Disconnect-MsalEssentials`, plus real sign-in failure cases for unknown applications and unregistered `http://localhost` redirect URIs. These tests **do sign in and use the network**: they open the browser for a real Microsoft Entra ID sign-in and call Microsoft Graph to verify that the returned and renewed tokens are accepted. They check that a real connection and token are returned, silent renewal works, disconnect clears the connection, and Entra ID authentication errors ultimately surface as `MsalEssentials.Timeout`. They require a configured tenant and are intended to be run interactively, not unattended or in CI.
- **Workflow**
  - `.github/workflows/ci.yml` to run checks and pester on push and pull requests.
  - `.github\workflows\release.yml` to build the git release.
    - _Added to this entry after the release (missing at the time of 1.0.0, nothing changed in 1.1.0):_
      - Tests run as one job per PowerShell edition (Windows PowerShell 5.1 and PowerShell 7). `-AllEditions` from a single PowerShell 7 job made the Windows PowerShell child process inherit the `PSModulePath` of PowerShell 7, which breaks the Pester installation.
      - Job `publish-gallery` publishes the packaged module to the PowerShell Gallery after the GitHub release. It stays switched off until the repository variable `PUBLISH_TO_GALLERY` is `true`, and it runs in the `powershell-gallery` environment, which can require your approval and holds the `PSGALLERY_API_KEY` secret.
- **Build**
  - `build/Build-Module.ps1` create the release folder `output` with all files needed for a new build/release/version.
- **Documentation**
  - General conventions in [`branching-model.md`](/docs/conventions/branching-model.md), [`commit-messages.md`](/docs/conventions/commit-messages.md) and [`naming-conventions.md`](/docs/conventions/naming-conventions.md)
  - Notes and further information in [`Microsoft.Identity.Client-dependency.md`](/docs/notes/Microsoft.Identity.Client-dependency.md) and [`MSAL-TLDR.md`](/docs/notes/MSAL-TLDR.md)
  - Important files
    - [`CONTRIBUTING.md`](/CONTRIBUTING.md)
    - [`CHANGELOG.md`](/CHANGELOG.md)
    - [`LICENSE`](/LICENSE)
    - [`README.md`](/README.md)
    - [`SECURITY.md`](/SECURITY.md)
    - [`THIRD-PARTY-NOTICES.md`](/THIRD-PARTY-NOTICES.md)
