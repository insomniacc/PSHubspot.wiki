# Associations

Associations link CRM records, e.g a contact to its companies. Each association has one or more types (labels): HubSpot's own (e.g type 1, Primary company) and custom labels.

```powershell
# Default (unlabelled) association, and a labelled one
New-HubSpotAssociation -ObjectType contacts -Id 51 -ToObjectType companies -ToId 1001
New-HubSpotAssociation -ObjectType contacts -Id 51 -ToObjectType companies -ToId 1002 -AssociationTypeId 1

# Associated records, piped into the object commands
Get-HubSpotAssociation -ObjectType deals -Id 7 -ToObjectType contacts | Get-HubSpotContact -Properties email

# Many records at once (1000 per call)
Get-HubSpotContact -Limit 200 | Invoke-HubSpotAssociationBatch -ObjectType contacts -ToObjectType companies -Action Read

Remove-HubSpotAssociation -ObjectType contacts -Id 51 -ToObjectType companies -ToId 1001
```

Custom labels and limits on how many records can be associated:

```powershell
Get-HubSpotAssociationLabel -ObjectType contacts -ToObjectType companies
$Label = New-HubSpotAssociationLabel -ObjectType contacts -ToObjectType companies -Name 'decision_maker' -Label 'Decision maker'
$TypeId = ($Label | Where-Object fromObjectTypeId -eq '0-1').typeId   # one type per direction

# HubSpot needs the original -Name to rename a label
Set-HubSpotAssociationLabel -ObjectType contacts -ToObjectType companies -AssociationTypeId $TypeId -Name 'decision_maker' -Label 'Key decision maker'

Set-HubSpotAssociationLimit -ObjectType contacts -ToObjectType companies -AssociationTypeId $TypeId -Category USER_DEFINED -MaxToObjectIds 3 -New
```
