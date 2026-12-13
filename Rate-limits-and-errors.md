# Rate limits and errors

HubSpot limits how many calls an app makes in a rolling 10 seconds, per second (search) and per day. When a call is rate limited (429) the module waits for the window to reset and tries again, up to `-MaxRetries` times. The daily limit is not retried. 503 responses are retried with a backoff, and so are 502 and 504 responses and connection failures for anything but POST: a POST may already have been processed (e.g a record created), so retrying it could do it twice.

A failed call writes a non-terminating error with HubSpot's message, category and correlation ID (include this in HubSpot support requests), and returns nothing. Use `-ErrorAction Stop` to throw instead:

```powershell
try{
    Set-HubSpotContact -Id 51 -Properties @{ not_a_property = 1 } -ErrorAction Stop
}catch{
    $_.Exception.Message
    # HubSpot: Property values were not valid: [...PROPERTY_DOESNT_EXIST...] (VALIDATION_ERROR) CorrelationId: ... [PATCH https://api.hubapi.com/crm/objects/2026-09/contacts/51]
}
```
