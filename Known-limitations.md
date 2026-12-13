# Known limitations

These come from HubSpot, not from the module. The commands are built from HubSpot's API reference, but couldn't be fully tested on an Enterprise trial account.

**Untested: HubSpot restricts access**
- Partner clients and partner services (`*-HubSpotPartnerClient`, `*-HubSpotPartnerService`): HubSpot returns MISSING_SCOPES even with their scopes, these are for HubSpot partners only.
- Business units (`Get-HubSpotBusinessUnit`): needs the business units add-on, whose scope can't be added on a trial.
- Transactional email (`Send-HubSpotMarketingEmail -Transactional`, `*-HubSpotSmtpToken`): needs the transactional email add-on.
- Payment account status (`Get-HubSpotPaymentAccount`), sales email templates (`*-HubSpotEmailTemplate*`) and deleting sequences (`Remove-HubSpotSequence`): HubSpot says their scopes "aren't available for public use", also for OAuth apps.
- Pipeline governance, stage permissions and approvals (`*-HubSpotPipelineStagePermission`, `*-HubSpotPipelineApproval`), and custom channel accounts and messages (`*-HubSpotCustomChannelAccount`, `*-HubSpotCustomChannelMessage`): an OAuth app can list their scopes, but HubSpot left them out when the trial account installed the app, so calls return MISSING_SCOPES.
- IP range change subscriptions (`*-HubSpotIpRangeSubscription`): HubSpot says the developer API key "does not have proper permissions", and no setting grants them.
- Timeline events (`New-HubSpotTimelineEvent`, `Resolve-HubSpotTimelineEventType`): event types are defined in a developer project's app-events component, which HubSpot only approves for technology partners' Marketplace apps.
- Blog and blog post translations (`New-HubSpotContentTranslation -Type Blog` or `BlogPost`): a blog on the account's default hs-sites domain can't get a language variant ("doesn't have permission to publish blog on domain"), and a post can only be translated into a language its blog has. Blog tag translations work.

**Untested: HubSpot fails the call**
- Marketing event app settings (`Set-HubSpotMarketingEventSetting`) return HTTP 488, for both a static auth and an OAuth app.
- Inbound calls logged with a call record (`New-HubSpotInboundCall` without `-NoEngagement`) return INTERNAL_ERROR ("Failed to create call engagement"); with `-NoEngagement` they work.
- Content audit log exports (`Export-HubSpotContentAuditLog`): HubSpot accepts the request, but no email with the file arrived, in the inbox or in spam.
- Media bridge property and property group writes (`New-HubSpotProperty -AppId`, `New-HubSpotPropertyGroup -AppId`) return "There was a problem with the request." with a body that matches the spec. Registering, object definitions, the video association and event visibility work.

**HubSpot behaves differently from its documentation (December 2026)**
- Custom workflow actions: the documented `automation/actions/2026-09` path returns 404, so the `*-HubSpotWorkflowAction*` commands use `automation/v4/actions`. They will switch once the documented path works.
- URL mappings: the URL redirects spec's `cms/url-redirects/2026-09/url-mappings` path isn't routed (HubSpot reads `url-mappings` as a redirect ID), so the `*-HubSpotUrlMapping` commands use `url-mappings/2026-09`.
- `Set-HubSpotExchangeRateVisibility` shows and hides currencies in HubSpot, but with central exchange rates on, the `visibleInUI` that `Get-HubSpotExchangeRate` returns doesn't follow it (it can stay true for a hidden currency, or false for a shown one).
- `Set-HubSpotDataSource`: HubSpot requires the data source's name when changing a JSON data source's columns or records, although the spec marks it optional, so `-Name` is mandatory there.
- `Set-HubSpotFile -IsUsableInContent $false` has no effect: HubSpot keeps `isUsableInContent` true.
- Price book items: prices are sent as strings (the spec says numbers), and setting an item's `status` to inactive fails, so the commands don't send it. Items can only be changed while their price book is inactive.
