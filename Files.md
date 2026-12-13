# Files

Files and folders of the file manager, by ID or path. Uploads and imports are private unless `-Access` says otherwise.

```powershell
New-HubSpotFileFolder -Name 2026 -ParentPath /images
Get-ChildItem ./photos -Filter *.jpg | New-HubSpotFile -FolderPath /images/2026 -Access PUBLIC_NOT_INDEXABLE
Import-HubSpotFile -Url 'https://www.example.com/logo.png' -FolderPath /images -Wait
Get-HubSpotFile -FolderId 537541106935 -Type IMG -Sort -size | Select-Object name, size, url
Save-HubSpotFile -Id 537536055520 -OutFile ./logo.png
(Get-HubSpotFileSignedUrl -Id 537536055520 -ExpirationSeconds 600).url
```
