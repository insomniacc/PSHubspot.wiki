# Events

Custom events (Enterprise) are defined once, then sent with the definition's `fullyQualifiedName`. Any record's events can be read back.

```powershell
$SignedUp = New-HubSpotEventDefinition -Label 'Signed up' -PrimaryObject CONTACT -Properties @{ label = 'Plan'; name = 'plan'; type = 'string' }
Send-HubSpotEvent -EventName $SignedUp.fullyQualifiedName -Email jane@example.com -Properties @{ plan = 'pro' }
Get-HubSpotEvent -ObjectType contact -ObjectPropertyFilter @{ email = 'jane@example.com' } -EventType $SignedUp.fullyQualifiedName
```
