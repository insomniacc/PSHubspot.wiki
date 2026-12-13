# CMS

Pages, blog posts, authors, tags, landing page folders and blogs use the `*-HubSpotContent` commands with `-Type`. Pages and posts are edited as drafts and published, like HubDB tables (Content Hub or Marketing Hub Professional), which are given by ID or name.

```powershell
$Page = New-HubSpotContent -Type SitePage -Properties @{ name = 'Pricing'; slug = 'pricing'; templatePath = 'my-theme/templates/page.html' }
Set-HubSpotContent -Type SitePage -Id $Page.id -Properties @{ htmlTitle = 'Pricing | Example' } -Draft
Publish-HubSpotContent -Type SitePage -Id $Page.id -PublishDate (Get-Date).AddDays(1)
New-HubSpotContentTranslation -Type SitePage -Id $Page.id -Language fr
Get-HubSpotContent -Type BlogPost -Filter @{ name__icontains = 'release' } -Property name, url

$Columns = @{ id = 1; name = 'title'; label = 'Title'; type = 'TEXT'; options = @() }, @{ id = 2; name = 'price'; label = 'Price'; type = 'NUMBER'; options = @() }
New-HubSpotHubDbTable -Name products -Label 'Products' -Columns $Columns
Import-Csv ./products.csv | ForEach-Object { @{ values = @{ title = $_.Title; price = [double]$_.Price } } } | New-HubSpotHubDbRow -Table products
Publish-HubSpotHubDbTable -Table products
Get-HubSpotHubDbRow -Table products -Filter @{ price__gt = 10 } -Sort '-price'
Export-HubSpotHubDbTable -Table products -Path ./products.xlsx -Format XLSX

# Redirects, the developer file system and the content audit log
New-HubSpotUrlRedirect -RoutePrefix '/old-pricing' -Destination '/pricing'
if(Test-HubSpotSourceCode -Path 'my-theme/templates/home.html' -File ./home.html){ Set-HubSpotSourceCode -Path 'my-theme/templates/home.html' -File ./home.html }
Get-HubSpotContentAuditLog -EventType DELETED -Limit 20

# Media bridge apps (developer API key): media object types, their properties and schemas (-AppId on the property and schema commands), and oEmbed domains
New-HubSpotMediaBridgeObjectDefinition -AppId 123456 -MediaType VIDEO
$Video = (Get-HubSpotMediaBridgeObjectDefinition -AppId 123456 -MediaType VIDEO).objectTypeId
Get-HubSpotProperty -AppId 123456 -ObjectType $Video
New-HubSpotMediaBridgeOEmbedDomain -AppId 123456 -Scheme 'https://media.example.com/*' -Url 'https://media.example.com/oembed'
```
