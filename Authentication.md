# Authentication

`Set-HubSpotAuth` sets authentication for the session. Secrets are passed as SecureStrings, so they can come from `Read-Host -AsSecureString` or [SecretManagement](https://learn.microsoft.com/powershell/utility-modules/secretmanagement/overview) instead of being written in scripts.

| Credential | Use | Command |
|---|---|---|
| Service key, static auth app token, legacy private app token | Most scripts and automation (HubSpot recommends a service key for scripts against one account) | `Set-HubSpotAuth -AccessToken $Token` |
| OAuth app with a refresh token | Apps installed in other accounts | `Set-HubSpotAuth -ClientId $Id -ClientSecret $Secret -RefreshToken $Refresh` |
| OAuth app, client credentials | Server to server apps | `Set-HubSpotAuth -ClientId $Id -ClientSecret $Secret -Scope 'crm.objects.contacts.read'` |
| Developer API key | App management APIs (e.g webhook subscriptions) | `-DeveloperApiKey $Key`, alone or with any of the above |

Personal access keys are not supported: HubSpot documents them for the HubSpot CLI only, with no documented way to exchange them for an access token.

OAuth access tokens are requested when `Set-HubSpotAuth` runs (so a wrong client ID or secret fails straight away) and renewed shortly before they expire.

```powershell
Set-HubSpotAuth -AccessToken (Get-Secret -Name HubSpotToken)

# Copy the authentication into another runspace
$Auth = Get-HubSpotAuth
Start-ThreadJob { Import-Module PSHubSpot; $using:Auth | Set-HubSpotAuth; Get-HubSpotContact -Limit 1 }
```

Other options: `-MaxRetries` (default 5), `-WebCallTimeoutSeconds`, `-ProxyUri` and `-ProxyCredential`.
