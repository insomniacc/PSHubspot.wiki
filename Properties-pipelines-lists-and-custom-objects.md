# Properties, pipelines, lists and custom objects

```powershell
# Properties, in their own group
New-HubSpotPropertyGroup -ObjectType contacts -Name 'loyalty' -Label 'Loyalty'
New-HubSpotProperty -ObjectType contacts -Name 'tier' -Label 'Tier' -Type enumeration -FieldType select -GroupName 'loyalty' -Options @{ label = 'Gold'; value = 'gold' }, @{ label = 'Silver'; value = 'silver' }
Get-HubSpotProperty -ObjectType contacts -Name tier, email

# Pipeline stages: deal stages need a probability, ticket stages a ticketState (OPEN or CLOSED)
Get-HubSpotPipeline -ObjectType deals
New-HubSpotPipelineStage -ObjectType deals -PipelineId default -Label 'Negotiation' -DisplayOrder 4 -Metadata @{ probability = '0.7' }

# Owners, e.g to set hubspot_owner_id
$Owner = Get-HubSpotOwner -Email 'jane@example.com'
Set-HubSpotDeal -Id 7 -Properties @{ hubspot_owner_id = $Owner.id }

# Lists: static (MANUAL) lists are filled by hand, members can be piped into the object commands
$List = New-HubSpotList -Name 'Event attendees' -ObjectTypeId 0-1 -ProcessingType MANUAL
Search-HubSpotContact -Query 'example.com' | Add-HubSpotListMember -ListId $List.listId
Get-HubSpotListMember -ListId $List.listId | Get-HubSpotContact -Properties email

# Imports and exports run in the background
$Import = New-HubSpotImport -Path ./contacts.csv -ObjectTypeId 0-1 -ColumnMapping @{ 'Email' = 'email'; 'First Name' = 'firstname' }
Get-HubSpotImport -ImportId $Import.id | Select-Object state, @{ n = 'counters'; e = { $_.metadata.counters } }
$Export = Start-HubSpotExport -ObjectType contacts -Properties email, firstname
(Get-HubSpotExport -ExportId $Export.id -Status).result   # the file's URL once COMPLETE

# Custom objects (Enterprise): the objectTypeId works as -ObjectType with the *-HubSpotObject commands
$Cars = New-HubSpotSchema -Name cars -SingularLabel Car -PluralLabel Cars -Properties @{ name = 'model'; label = 'Model'; type = 'string'; fieldType = 'text' } -PrimaryDisplayProperty model
New-HubSpotObject -ObjectType $Cars.objectTypeId -Properties @{ model = 'Roadster' }
```
