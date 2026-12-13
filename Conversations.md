# Conversations

Inboxes, threads and their messages. Actor IDs identify users (`A-<user ID>`) and email addresses (`E-<email>`).

```powershell
$Inbox = Get-HubSpotConversationInbox | Where-Object name -eq 'Inbox'
Get-HubSpotConversationThread -InboxId $Inbox.id -Status OPEN | Set-HubSpotConversationThread -AssigneeId "A-$((Get-HubSpotUser -Id jane@example.com).id)"
Get-HubSpotConversationThread -ContactId 101 | Get-HubSpotConversationMessage
Send-HubSpotConversationMessage -ThreadId 7890 -Text 'Escalated to billing' -Comment

# Custom channels of an app (developer API key), and a token identifying a signed in visitor to the chat widget
New-HubSpotCustomChannel -AppId 123456 -Name 'SMS' -WebhookUrl 'https://example.com/hubspot' -Capabilities @{ deliveryIdentifierTypes = @('HS_PHONE_NUMBER') }
(New-HubSpotVisitorToken -Email jane@example.com).token
```
