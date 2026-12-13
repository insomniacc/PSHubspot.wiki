# Marketing

Marketing emails are created as drafts; publishing and single sends need Marketing Hub Enterprise or the transactional email add-on. Marketing events are identified by HubSpot's ID (objectId) or by the IDs of the external system that runs them.

```powershell
$Mail = New-HubSpotMarketingEmail -Name 'March newsletter' -Subject 'News for March'
Set-HubSpotMarketingEmail -EmailId $Mail.id -Draft -Subject 'News for March (updated)'   # changes only the draft
Get-HubSpotMarketingEmailRevision -EmailId $Mail.id
Get-HubSpotMarketingEmailStatistic -Start (Get-Date).AddDays(-30) -End (Get-Date) -Interval DAY

# Webinar registrations and attendance, by contact ID or email
$Webinar = New-HubSpotMarketingEvent -ExternalAccountId 'zoom-1' -ExternalEventId 'webinar-42' -Name 'Product tour' -Organizer 'Acme' -Start '2027-01-20 15:00' -End '2027-01-20 16:00'
Get-HubSpotContact -Id 123 | Add-HubSpotMarketingEventParticipant -MarketingEventId $Webinar.objectId -State register
Get-HubSpotMarketingEventParticipation -MarketingEventId $Webinar.objectId   # counts update shortly after

# Campaigns group emails, events, pages and other assets
$Campaign = New-HubSpotCampaign -Name 'Spring launch' -StartDate 2027-03-01 -EndDate 2027-05-31
Add-HubSpotCampaignAsset -CampaignId $Campaign.id -AssetType MARKETING_EMAIL -AssetId $Mail.id

# Email subscriptions, by email address (100 per call)
$Newsletter = Get-HubSpotSubscriptionType | Where-Object name -eq 'Marketing Information'
'jane@example.com', 'john@example.com' | Set-HubSpotSubscriptionStatus -SubscriptionId $Newsletter.id -Status Subscribed -LegalBasis CONSENT_WITH_NOTICE -LegalBasisExplanation 'Signed up at our event'
Get-HubSpotSubscriptionStatus 'jane@example.com'
```
