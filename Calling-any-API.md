# Calling any API

`Invoke-HubSpotRestMethod` calls any HubSpot API with the session's authentication, building the query string, sending the body as JSON and, with `-Paginate`, returning the `results` of every page. `Invoke-HubSpotWebRequest` returns the raw response (status code and headers) instead.

```powershell
Invoke-HubSpotRestMethod -Uri 'crm/properties/2026-09/contacts' | Select-Object -ExpandProperty results
Invoke-HubSpotRestMethod -Uri 'crm/objects/2026-09/contacts/search' -Method Post -Body @{ query = 'maria'; limit = 100 } -Paginate -Limit 500
Invoke-HubSpotRestMethod -Uri 'app-webhooks/2026-09/12345/subscriptions' -UseDeveloperApiKey
(Invoke-HubSpotWebRequest -Uri 'crm/objects/2026-09/contacts?limit=1').Headers['X-HubSpot-RateLimit-Remaining']
```
