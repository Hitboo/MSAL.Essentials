# MSAL.Essentials <!-- omit from toc -->

[![CI](https://github.com/Hitboo/MSAL.Essentials/actions/workflows/ci.yml/badge.svg?branch=develop)](https://github.com/Hitboo/MSAL.Essentials/actions/workflows/ci.yml)

Lightweight PowerShell [Microsoft Authentication Library (MSAL)](https://learn.microsoft.com/en-us/entra/identity-platform/msal-overview) wrapper.

- Delegated permissions (sign in as a user through the system browser, or with a device code for compatibility, not recommended)
- Application permissions (sign in as the app itself with a certificate, a client secret or workload identity federation)
- Managed identity (sign in as the Azure resource the code runs on, system- or user-assigned)

> [!NOTE]
> **👋 First open source project**  
> This is my first open source project and my first time building a PowerShell module.
> It is also my first time using [Pester](https://pester.dev/) for testing, and I'm experimenting
> with LLM-assisted development along the way. Expect rough edges.  
> **Feedback is very welcome**: issues, suggestions, code review and PRs are all appreciated.

## Table of contents<!-- omit from toc -->

- [Disclaimer](#disclaimer)
  - [This module is NOT supported by Microsoft](#this-module-is-not-supported-by-microsoft)
  - [AI](#ai)
- [Getting started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Dependencies](#dependencies)
  - [Limitations](#limitations)
  - [Install](#install)
    - [PowerShell Gallery](#powershell-gallery)
    - [Import it from a copy of this repository](#import-it-from-a-copy-of-this-repository)
  - [App registration](#app-registration)
  - [How to use it](#how-to-use-it)
  - [Commands](#commands)
- [Troubleshooting](#troubleshooting)
- [Security](#security)
- [Contributing](#contributing)
- [License](#license)

## Disclaimer

### This module is NOT supported by Microsoft

Please use higher level APIs which are officially supported:

- [Microsoft Graph PowerShell SDK](https://learn.microsoft.com/powershell/microsoftgraph/get-started?view=graph-powershell-1.0)
- [Azure PowerShell SDK](https://learn.microsoft.com/powershell/azure/new-azureps-module-az?view=azps-10.0.0)
  
### AI

Parts of this module were written with AI assistance (LLM-generated / "vibe coded"). Review the code before using it in production, especially anything touching authentication or credential handling.

I want to be as transparent as possible about this. AI is used as an assisting tool, not to write everything for me — I still review the code myself and test it before use.

## Getting started

### Prerequisites

- Windows PowerShell 5.1 (with .NET Framework 4.7.2 or later) or PowerShell 7.x
- An app registration in Microsoft Entra ID (see [App registration](#app-registration)). For a quick test you can use the Microsoft Graph Command Line Tools app.
- Basic knowledge of MSAL is recommended.  
  Some sources I used:
  - [Overview of the Microsoft Authentication Library (MSAL) | MS Learn](https://learn.microsoft.com/en-us/entra/identity-platform/msal-overview)
  - [Microsoft Authentication Library for .NET](https://learn.microsoft.com/en-us/entra/msal/dotnet/)
  - [No Passwords, No Problem: Secure Azure Authentication with MSAL & PowerShell - Ben Reader - PSC](https://youtu.be/UgdhicrPn9c?si=Ult04oswPESN4sTX)

### Dependencies

This module bundles [Microsoft.Identity.Client](https://www.nuget.org/packages/Microsoft.Identity.Client) (MSAL.NET) as its underlying token-acquisition library, together with the assemblies it depends on (for example `Microsoft.IdentityModel.Abstractions` and `System.Text.Json`).

The bundled libraries, their exact versions and their SHA-256 hashes are listed in [`src/lib/dependencies.json`](src/lib/dependencies.json). Their licenses are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

Since Microsoft.Identity.Client targets different .NET runtimes for PowerShell 5.1 (Desktop) vs PowerShell 7.x (Core), the binaries are bundled per-runtime under `src/lib/` and the correct set is loaded automatically at import time based on `$PSEdition` — no manual step required.

### Limitations

This Module only supports minimal ways to get a MSAL token. For more complex tasks I recommend looking into other projects like:

- [PSMSALNet](https://github.com/SCOMnewbie/PSMSALNet/tree/main)
- [powershell-module-entraidaccesstoken](https://github.com/fortytwoservices/powershell-module-entraidaccesstoken/tree/main)

Also good to know:

- The interactive sign-in uses the system browser. The embedded web view is not included. The Windows broker (WAM) is not supported, because the package it needs (`Microsoft.Identity.Client.NativeInterop`) is no longer MIT licensed and may not be redistributed. See [MSAL.NET issue #6118](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/issues/6118). WAM might be added once that package is available under the MIT License again (details in [Auth-Types.md](/docs/notes/Auth-Types.md#5-wam-broker-)). A device code sign-in exists for compatibility, but is not recommended (see [Device code](#device-code-not-recommended)).
- The module compiles a small C# helper when it is imported, so it does not support PowerShell's Constrained Language Mode.
- It is tested on Windows with Windows PowerShell 5.1 and PowerShell 7. Linux and macOS are not tested.
- Tokens are only kept in memory for the current PowerShell session. Nothing is written to disk.
- It works from a UI thread, such as a WPF or WinForms app (fixed in 1.2.1). An interactive sign-in blocks the calling thread until it completes or `-TimeoutSeconds` runs out, so the window shows "Not responding" meanwhile. To keep the window responsive, run the sign-in outside the UI thread.
- Most failed sign-ins show up as a timeout. See [Troubleshooting](#troubleshooting).

### Install

#### PowerShell Gallery

```powershell
Install-Module -Name 'MSAL.Essentials' -Scope CurrentUser
Import-Module -Name 'MSAL.Essentials'
```

#### Import it from a copy of this repository

```powershell
git clone https://github.com/Hitboo/MSAL.Essentials.git
Import-Module -Name '.\MSAL.Essentials\src\MSAL.Essentials.psd1'
```

If you download the repository as a ZIP file instead of cloning it, Windows marks the files as downloaded from the internet, and PowerShell may refuse to run them. Unblock them after extracting:

```powershell
Get-ChildItem -Path '.\MSAL.Essentials' -Recurse | Unblock-File
```

### App registration

The setting **Allow public client flows** (Entra admin center > **App registrations** > your app > **Authentication** > **Advanced settings**) depends on how you sign in:

| Sign-in | Allow public client flows |
| --- | --- |
| Browser (`Connect-MsalEssentials` without a credential) | Not needed. Entra ID recognizes the public client by its **Mobile and desktop applications** redirect URI, so **No** works. |
| Device code (`-UseDeviceCode`, not recommended) | **Yes** is required. Without it Entra ID answers with `AADSTS7000218`. |
| Application (`-Certificate`, `-ClientSecret`, `-FederatedToken`, `-FederatedTokenFile`) | Must be **No**. Otherwise Entra ID rejects the certificate, secret or federated token. |
| Managed identity (`-ManagedIdentity`) | No app registration. |

Turning it on only for device code also allows other public client flows for that app. If you need device codes, consider a separate app registration for them.

#### Delegated permissions (sign in as a user)

The sign-in opens your default browser and receives the answer on a local `http://localhost` address. The app registration needs that redirect URI:

1. Open the Microsoft Entra admin center, then **App registrations**, your app and **Authentication**.
2. Choose **Add a platform**, then **Mobile and desktop applications**.
3. Add the redirect URI `http://localhost` (without a port). Entra ID ignores the port for localhost addresses.
4. Under **API permissions**, add the delegated permissions you need.

For testing you can use the **Microsoft Graph Command Line Tools** app (client ID `14d82eec-204b-4c2f-b7e8-296a70dab67e`). It works out of the box, but it belongs to Microsoft, you can't change it, and it is not recommended for production.

To use another loopback address, for example a fixed port, pass `-RedirectUri 'http://localhost:1234'` to `Connect-MsalEssentials` and register the same URI. Only loopback addresses work with the system browser.

#### Device code (not recommended)

> [!WARNING]
> Use the browser sign-in above wherever you can. Device codes are a common phishing method, and Microsoft recommends blocking the device code flow wherever possible, so many tenants block it with Conditional Access. `-UseDeviceCode` is only included for compatibility, for sessions that can't open a browser (SSH, a server core installation, a container). See [Delegated sign-in with a device code](docs/examples/Delegated-DeviceCode.md).

`Connect-MsalEssentials -UseDeviceCode` shows a message with a page and a code, and copies the code to the clipboard where one is available. You open the page on any device, enter the code and sign in there. The token is delegated, like after a browser sign-in.

1. Open the Microsoft Entra admin center, then **App registrations**, your app and **Authentication**.
2. Under **Advanced settings**, set **Allow public client flows** to **Yes**. Without it, Entra ID answers with `AADSTS7000218`. No redirect URI is needed. Your apps for the browser sign-in don't need this setting, see the table above.
3. Under **API permissions**, add the delegated permissions you need, as for the browser sign-in.

The **Microsoft Graph Command Line Tools** app (client ID `14d82eec-204b-4c2f-b7e8-296a70dab67e`) allows the device code flow, so it works for a test. Only enter a code that you requested yourself.

#### Application permissions (sign in as the app)

The app signs in as itself with a certificate or a client secret. No browser and no redirect URI are needed. The app registration needs a credential and application permissions:

1. Open the Microsoft Entra admin center, then **App registrations**, your app and **Certificates & secrets**.
2. Add a credential:
   - **Certificates**: upload the public part (`.cer`) of a certificate whose private key you keep (recommended). See [Create a certificate for testing](docs/examples/Create-TestCertificate.md).
   - **Client secrets**: create a secret and copy its **Value** right away. Entra ID shows it only once. The **Secret ID** does not work.
3. Under **API permissions**, add the **application** permissions you need (not delegated ones) and choose **Grant admin consent**. Without consent a token is issued, but it has no roles and Microsoft Graph answers with `403`.
4. Under **Authentication**, keep **Allow public client flows** set to **No**. Otherwise Entra ID rejects the certificate or secret.

A certificate is the safer choice for production, because a secret is a shared password that can leak. Application permissions always use one scope that ends with `/.default`, for example `https://graph.microsoft.com/.default` (the default).

#### Workload identity federation (sign in as the app, without a secret)

Where the job runs on a platform that issues its own tokens (GitHub Actions, Azure DevOps, Kubernetes, another cloud), the app can sign in with that token instead of a certificate or secret. Nothing secret is stored.

1. Set up application permissions as above (steps 3 and 4), but skip the certificate or secret.
2. Under **Certificates & secrets** > **Federated credentials**, add a credential for the platform. Issuer, subject and audience (usually `api://AzureADTokenExchange`) must match the platform's token exactly.
3. Pass the token with `-FederatedToken`, or the path of a token file with `-FederatedTokenFile`.

A token passed with `-FederatedToken` is also used for renewal, so the connection can't be renewed once that token has expired; connect again with a new one. A token file is read again for every new token. See [Application sign-in with workload identity federation](docs/examples/Application-WorkloadIdentityFederation.md).

#### Managed identity (sign in as the Azure resource)

A managed identity needs no app registration, no credential and no redirect URI. Azure manages it for the resource the code runs on.

1. Turn on the managed identity of the resource, for example in the Azure portal under your VM > **Identity**. A system-assigned identity belongs to that one resource. A user-assigned identity is created under **Managed Identities** and can be attached to several resources.
2. Give the identity permissions on the target:
   - **Azure resources** (Key Vault, Storage, ...): add an Azure role under **Access control (IAM)** of the resource.
   - **Microsoft Graph and other APIs**: grant application permissions with the Microsoft Graph API. The portal has no **API permissions** page for a managed identity. See [Grant Microsoft Graph permissions to a managed identity](docs/examples/Grant-ManagedIdentityGraphPermission.md).

Like application permissions, a managed identity uses one scope that ends with `/.default`.

### How to use it

Every example is a complete script: connect, call Microsoft Graph, clean up.

| Example | Sign in as | Use it for |
| --- | --- | --- |
| [Delegated sign-in through the browser](docs/examples/Delegated-SystemBrowser.md) | the current user | interactive scripts that act on behalf of a user |
| [Delegated sign-in with a device code](docs/examples/Delegated-DeviceCode.md) (not recommended) | the current user, signing in on another device | compatibility only: sessions that can't open a browser, where your tenant allows the device code flow |
| [Application sign-in with a certificate](docs/examples/Application-Certificate.md) | the app itself | unattended scripts and automation (recommended) |
| [Application sign-in with a client secret](docs/examples/Application-ClientSecret.md) | the app itself | quick tests, or where a certificate is not possible |
| [Application sign-in with workload identity federation](docs/examples/Application-WorkloadIdentityFederation.md) | the app itself, with a token from GitHub Actions, Kubernetes or another platform | pipelines and workloads outside Azure, without a stored secret |
| [Managed identity sign-in](docs/examples/ManagedIdentity.md) | the Azure resource (system- or user-assigned identity) | scripts that run on an Azure VM, App Service, Azure Functions or an Azure Arc-enabled server |
| [Create a certificate for testing](docs/examples/Create-TestCertificate.md) | (setup) | a self-signed certificate for the certificate example |
| [Grant Microsoft Graph permissions to a managed identity](docs/examples/Grant-ManagedIdentityGraphPermission.md) | (setup) | the application permission `User.Read.All` for the managed identity example |

### Commands

| Command | What it does |
| --- | --- |
| `Connect-MsalEssentials` | Signs in as the current user through the default browser (or with `-UseDeviceCode`, not recommended), as the app itself with `-Certificate`, `-ClientSecret`, `-FederatedToken` or `-FederatedTokenFile`, or as the Azure resource with `-ManagedIdentity`, and keeps the connection in memory. `-PassThru` returns it, including the access token. |
| `Get-MsalEssentialsToken` | Returns the connection with a valid token and renews it when it expires soon. It never starts an interactive sign-in. |
| `Disconnect-MsalEssentials` | Clears the connection and the MSAL token cache. |

Parameters and examples: `Get-Help Connect-MsalEssentials -Full`.

## Troubleshooting

**The sign-in times out (`MsalEssentials.Timeout`).** Entra ID shows many errors on its own page in the browser and does not send them back to PowerShell. Examples are a redirect URI that is not registered (`AADSTS50011`) or a Conditional Access block. PowerShell only sees that the sign-in never finished. Look at the page in the browser to find the real error and its code. You can also wait longer with `-TimeoutSeconds` (default 120). With `-UseDeviceCode` a timeout means that the code was not entered and confirmed in time, or that it expired (default 300 seconds, at most 900, which is the usual lifetime of a device code).

Other errors come with a stable error ID in `$_.FullyQualifiedErrorId`. Details such as the error code and the correlation ID are in `$_.TargetObject`:

| Error ID | Meaning |
|---|---|
| `MsalEssentials.AppConfiguration` | Redirect URI, app not found, invalid scope or tenant, the app is set up as a public client (application permissions), or it does not allow public client flows (`-UseDeviceCode`). |
| `MsalEssentials.Unauthorized` | Consent is missing, the user is not assigned, the account is not in the tenant, or the client secret or certificate was rejected. |
| `MsalEssentials.ConditionalAccess` | A policy asks for MFA, a compliant device or another condition. With `-UseDeviceCode` it usually means that the tenant blocks the device code flow: sign in through the browser instead. |
| `MsalEssentials.Cancelled` | The sign-in was cancelled, or declined on the device where the device code was entered. |
| `MsalEssentials.ManagedIdentityUnavailable` | No managed identity was found. The code doesn't run on an Azure resource, or its managed identity is turned off. |
| `MsalEssentials.NotConnected` | There is no connection yet. Run `Connect-MsalEssentials`. |
| `MsalEssentials.ReconnectRequired` | The token expired and can't be renewed silently. Run `Connect-MsalEssentials` again. |

Add `-Verbose` to see what the module is doing.

## Security

- The module keeps tokens in memory only. It never writes them to disk.
- `Connect-MsalEssentials -PassThru` and `Get-MsalEssentialsToken` return the access token. Treat it like a password: don't log it, print it or share it. It is hidden from the default console display, but `Format-List *`, `ConvertTo-Json` and similar commands show it.
- When you are done, run `Disconnect-MsalEssentials` and remove the variables that hold the token. An access token that was already issued stays valid until it expires.
- Found a security problem? Please follow [SECURITY.md](SECURITY.md) and don't open a public issue.

## Contributing

Contributions and feedback are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first. Changes are listed in the [CHANGELOG](CHANGELOG.md).

## License

[MIT](LICENSE). The bundled third-party libraries have their own licenses, see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
