# Data Studio

Data sources bring external data into Data Studio, from a file or as records. A record ID column makes pushed records update the ones with the same ID.

```powershell
$Source = New-HubSpotDataSource -Name 'Signups' -Column ([ordered]@{ id = 'INTEGER'; plan = 'STRING'; signup_date = 'DATE' }) -RecordId id
Import-Csv .\signups.csv | Add-HubSpotDataSourceRecord -Id $Source.datasourceId
(Get-HubSpotDataSource -Id $Source.datasourceId).lastIngestionStatus

New-HubSpotDataSource -File (Get-Item .\sales.xlsx) -Column ([ordered]@{ region = 'STRING'; amount = 'DECIMAL' }) -SheetIndex 0
```
