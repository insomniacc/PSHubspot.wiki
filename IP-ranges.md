# IP ranges

HubSpot's IP ranges, e.g for firewall rules. Apps can subscribe a webhook URL to changes (developer API key).

```powershell
Get-HubSpotIpRange -Service API -Simple
New-HubSpotIpRangeSubscription -AppId 123456 -WebhookUrl 'https://example.com/hubspot-ip-ranges'
```
