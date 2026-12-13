# CRM records

Every CRM object type has `Get`, `Search`, `New`, `Set` and `Remove` commands, e.g `Get-HubSpotContact`, `Search-HubSpotDeal`. The `*-HubSpotObject` commands they are built on work with any object type, including custom objects (`-ObjectType 2-123456`) and type IDs (`0-1`).

| Type | Noun | Type | Noun |
|---|---|---|---|
| appointments | Appointment | listings | Listing |
| calls | Call | meetings | Meeting |
| carts | Cart | notes | Note |
| commerce_payments | CommercePayment | orders | Order |
| communications | Communication | partner_clients | PartnerClient |
| companies | Company | partner_services | PartnerService |
| contacts | Contact | postal_mail | PostalMail |
| contracts | Contract | products | Product |
| courses | Course | projects | Project |
| deals | Deal | quotes | Quote |
| discounts | Discount | services | Service |
| emails | Email | subscriptions | Subscription |
| feedback_submissions | FeedbackSubmission | tasks | Task |
| fees | Fee | taxes | Tax |
| goal_targets | GoalTarget | tickets | Ticket |
| invoices | Invoice | users | CrmUser |
| leads | Lead | line_items | LineItem |

## Getting records

```powershell
Get-HubSpotContact                                    # every contact, following pagination
Get-HubSpotContact -Limit 10 -Properties email,phone   # HubSpot only returns a few default properties unless asked
Get-HubSpotContact -Id 51
Get-HubSpotContact -Id 'maria@example.com' -IdProperty email
Get-HubSpotDeal -Id 7 -Associations contacts,companies -PropertiesWithHistory dealstage
Get-HubSpotContact -Archived                          # records in the recycle bin
```

## Searching

`-Filter` filters must all match. For OR, pass several `-FilterGroups`: a record matches if any group matches. HubSpot returns at most 10,000 results for one search, and new or changed records can take a few seconds to appear.

```powershell
Search-HubSpotContact -Filter @{ propertyName = 'lifecyclestage'; operator = 'EQ'; value = 'customer' }, @{ propertyName = 'createdate'; operator = 'GTE'; value = '2026-01-01' }

Search-HubSpotTicket -FilterGroups @{ filters = @(@{ propertyName = 'hs_ticket_priority'; operator = 'EQ'; value = 'HIGH' }) }, @{ filters = @(@{ propertyName = 'subject'; operator = 'CONTAINS_TOKEN'; value = 'urgent' }) }

Search-HubSpotDeal -Query 'renewal' -Sorts @{ propertyName = 'amount'; direction = 'DESCENDING' } -Properties dealname,amount -Limit 20
```

## Creating, updating and deleting

```powershell
$Company = New-HubSpotCompany -Properties @{ name = 'Acme'; domain = 'acme.example' }
Set-HubSpotCompany -Id $Company.id -Properties @{ industry = 'COMPUTER_SOFTWARE' }

# Commands take records from the pipeline by their id
Search-HubSpotContact -Filter @{ propertyName = 'email'; operator = 'CONTAINS_TOKEN'; value = '*@old.example' } | Remove-HubSpotContact

Remove-HubSpotContact -Id 'maria@example.com' -IdProperty email -GDPR   # permanent GDPR delete
Merge-HubSpotObject -ObjectType contacts -PrimaryId 51 -MergeId 101
```

`Remove`, `Merge` and GDPR deletes ask for confirmation, use `-Confirm:$false` in scripts. All commands that change data support `-WhatIf`.

## Batches

`Invoke-HubSpotObjectBatch` creates, reads, updates, upserts or archives any number of records, 100 per call. A record that fails writes an error, the rest of the batch still completes.

```powershell
Import-Csv contacts.csv | ForEach-Object { @{ id = $_.Email; idProperty = 'email'; properties = @{ firstname = $_.First; lastname = $_.Last } } } |
    Invoke-HubSpotObjectBatch -ObjectType contacts -Action Upsert

Get-HubSpotContact -Limit 500 | Invoke-HubSpotObjectBatch -ObjectType contacts -Action Read -Properties email,hs_lead_status
```
