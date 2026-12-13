# Webhooks

App webhooks use the developer API key. The webhooks journal uses the app's own access token (client credentials grant) with the `developer.webhooks_journal` scopes. HubSpot won't let an app list these scopes in its settings, but grants them when the token is requested.

```powershell
Set-HubSpotWebhookSetting -AppId 123456 -TargetUrl 'https://example.com/hubspot-webhooks' -MaxConcurrentRequests 10
New-HubSpotWebhookSubscription -AppId 123456 -EventType contact.propertyChange -PropertyName lifecyclestage
Get-HubSpotWebhookSubscription -AppId 123456 | Set-HubSpotWebhookSubscription -AppId 123456 -Active $false

# Journal: download the events of each entry from its url, then read on from its currentOffset
$JournalScopes = 'developer.webhooks_journal.read', 'developer.webhooks_journal.subscriptions.read', 'developer.webhooks_journal.subscriptions.write', 'developer.webhooks_journal.snapshots.read', 'developer.webhooks_journal.snapshots.write'
Set-HubSpotAuth -ClientId $ClientId -ClientSecret $ClientSecret -Scope $JournalScopes
$Entries = Get-HubSpotWebhookJournal -After $Offset -Count 100
$Entries | ForEach-Object { (Invoke-RestMethod $_.url).journalEvents }
$Offset = $Entries[-1].currentOffset
```
