# Automation

Sequences and their enrollments use the service account of a service key, or with `-UserId`, a user's. Custom workflow actions belong to an app and use the developer API key.

```powershell
Get-HubSpotSequence -Name 'Follow up' | Get-HubSpotSequencePerformance -Interval DAY
Get-HubSpotContact -Id 123 | Add-HubSpotSequenceEnrollment -SequenceId 952896710 -SenderEmail 'sales@example.com'

# A custom workflow action, with a function HubSpot runs before calling the action URL
$Labels = @{ en = @{ actionName = 'Send to ERP'; inputFieldLabels = @{ account = 'Account' } } }
$Field = @{ isRequired = $true; typeDefinition = @{ name = 'account'; type = 'string'; fieldType = 'text' }; supportedValueTypes = @('STATIC_VALUE') }
$Action = New-HubSpotWorkflowAction -AppId 123456 -ActionUrl 'https://example.com/hubspot' -ObjectTypes CONTACT -InputFields $Field -Labels $Labels
Set-HubSpotWorkflowActionFunction -AppId 123456 -DefinitionId $Action.id -FunctionType PRE_ACTION_EXECUTION -Source (Get-Content ./pre.js -Raw)
Set-HubSpotWorkflowAction -AppId 123456 -DefinitionId $Action.id -Published $true
```
