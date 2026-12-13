## General
- [Get-HubSpotAuth](Get-HubSpotAuth): Returns the HubSpot authentication set in the current session
- [Get-HubSpotOAuthToken](Get-HubSpotOAuthToken): Retrieves an OAuth token's details
- [Invoke-HubSpotRestMethod](Invoke-HubSpotRestMethod): Calls a HubSpot JSON API, with query string building and pagination
- [Invoke-HubSpotWebRequest](Invoke-HubSpotWebRequest): Makes an authenticated call to the HubSpot API
- [Revoke-HubSpotOAuthToken](Revoke-HubSpotOAuthToken): Revokes an OAuth refresh token
- [Set-HubSpotAuth](Set-HubSpotAuth): Sets HubSpot authentication for the current session.

## apps
- [Get-HubSpotAppFeatureFlag](Get-HubSpotAppFeatureFlag): Retrieves an app's feature flags
- [Get-HubSpotCallingExtension](Get-HubSpotCallingExtension): Retrieves an app's calling extension settings
- [Get-HubSpotCrmCard](Get-HubSpotCrmCard): Retrieves an app's classic CRM cards
- [Get-HubSpotVideoConferencingExtension](Get-HubSpotVideoConferencingExtension): Retrieves an app's video conferencing extension settings
- [Move-HubSpotCrmCardView](Move-HubSpotCrmCardView): Moves a classic CRM card's views to an app card
- [New-HubSpotCrmCard](New-HubSpotCrmCard): Creates a classic CRM card for an app
- [Remove-HubSpotAppFeatureFlag](Remove-HubSpotAppFeatureFlag): Deletes an app's feature flag, or its state in accounts
- [Remove-HubSpotCallingExtension](Remove-HubSpotCallingExtension): Deletes an app's calling extension settings
- [Remove-HubSpotCrmCard](Remove-HubSpotCrmCard): Deletes a classic CRM card
- [Remove-HubSpotVideoConferencingExtension](Remove-HubSpotVideoConferencingExtension): Deletes an app's video conferencing extension settings
- [Set-HubSpotAppFeatureFlag](Set-HubSpotAppFeatureFlag): Sets an app's feature flag
- [Set-HubSpotCallingExtension](Set-HubSpotCallingExtension): Creates or updates an app's calling extension settings
- [Set-HubSpotCrmCard](Set-HubSpotCrmCard): Updates a classic CRM card
- [Set-HubSpotVideoConferencingExtension](Set-HubSpotVideoConferencingExtension): Sets an app's video conferencing extension settings
- [Uninstall-HubSpotApp](Uninstall-HubSpotApp): Uninstalls the OAuth app from the account

## automation/actions
- [Complete-HubSpotWorkflowActionCallback](Complete-HubSpotWorkflowActionCallback): Completes blocked custom workflow action executions
- [Get-HubSpotWorkflowAction](Get-HubSpotWorkflowAction): Retrieves an app's custom workflow actions
- [Get-HubSpotWorkflowActionFunction](Get-HubSpotWorkflowActionFunction): Retrieves a custom workflow action's functions
- [Get-HubSpotWorkflowActionRevision](Get-HubSpotWorkflowActionRevision): Retrieves a custom workflow action's revisions
- [New-HubSpotWorkflowAction](New-HubSpotWorkflowAction): Creates a custom workflow action
- [Remove-HubSpotWorkflowAction](Remove-HubSpotWorkflowAction): Deletes a custom workflow action
- [Remove-HubSpotWorkflowActionFunction](Remove-HubSpotWorkflowActionFunction): Deletes a custom workflow action's function
- [Set-HubSpotWorkflowAction](Set-HubSpotWorkflowAction): Updates a custom workflow action
- [Set-HubSpotWorkflowActionFunction](Set-HubSpotWorkflowActionFunction): Adds or replaces a custom workflow action's function

## automation/emailtemplates
- [Get-HubSpotEmailTemplate](Get-HubSpotEmailTemplate): Retrieves sales email templates
- [Get-HubSpotEmailTemplateFolder](Get-HubSpotEmailTemplateFolder): Retrieves sales email template folders
- [New-HubSpotEmailTemplate](New-HubSpotEmailTemplate): Creates a sales email template
- [Set-HubSpotEmailTemplate](Set-HubSpotEmailTemplate): Updates a sales email template

## automation/sequences
- [Add-HubSpotSequenceEnrollment](Add-HubSpotSequenceEnrollment): Enrolls contacts in a sales sequence
- [Get-HubSpotSequence](Get-HubSpotSequence): Retrieves sales sequences
- [Get-HubSpotSequenceEnrollment](Get-HubSpotSequenceEnrollment): Retrieves a contact's sequence enrollment
- [Get-HubSpotSequencePerformance](Get-HubSpotSequencePerformance): Retrieves a sales sequence's performance
- [New-HubSpotSequence](New-HubSpotSequence): Creates a sales sequence
- [Remove-HubSpotSequence](Remove-HubSpotSequence): Deletes a sales sequence
- [Set-HubSpotSequence](Set-HubSpotSequence): Replaces a sales sequence

## cms/audit
- [Export-HubSpotContentAuditLog](Export-HubSpotContentAuditLog): Emails an export of the CMS content audit log
- [Get-HubSpotContentAuditLog](Get-HubSpotContentAuditLog): Retrieves the CMS content audit log

## cms/content
- [Add-HubSpotContentTranslation](Add-HubSpotContentTranslation): Adds existing content to another item's language group
- [Copy-HubSpotContent](Copy-HubSpotContent): Clones a page or blog post
- [Get-HubSpotContent](Get-HubSpotContent): Retrieves website pages, landing pages, blog posts, authors, tags, folders or blogs
- [Get-HubSpotContentRevision](Get-HubSpotContentRevision): Retrieves the revisions of a page, blog post, folder or blog
- [New-HubSpotContent](New-HubSpotContent): Creates website pages, landing pages, blog posts, authors, tags or folders
- [New-HubSpotContentTranslation](New-HubSpotContentTranslation): Creates a translation of a page, blog post, author, tag or blog
- [New-HubSpotPageVariation](New-HubSpotPageVariation): Starts an A/B test on a page
- [Publish-HubSpotContent](Publish-HubSpotContent): Publishes a page's or blog post's draft
- [Remove-HubSpotContent](Remove-HubSpotContent): Deletes website pages, landing pages, blog posts, authors, tags or folders
- [Remove-HubSpotContentTranslation](Remove-HubSpotContentTranslation): Removes content from its language group
- [Reset-HubSpotContentDraft](Reset-HubSpotContentDraft): Discards a page's or blog post's draft changes
- [Restart-HubSpotPageAbTest](Restart-HubSpotPageAbTest): Reruns an ended page A/B test
- [Restore-HubSpotContentRevision](Restore-HubSpotContentRevision): Restores a previous version of a page, blog post or folder
- [Set-HubSpotContent](Set-HubSpotContent): Updates website pages, landing pages, blog posts, authors, tags or folders
- [Set-HubSpotContentLanguage](Set-HubSpotContentLanguage): Changes the languages of a language group, or its primary item
- [Stop-HubSpotPageAbTest](Stop-HubSpotPageAbTest): Ends a page's A/B test

## cms/domains
- [Get-HubSpotDomain](Get-HubSpotDomain): Retrieves the account's website domains

## cms/hubdb
- [Copy-HubSpotHubDbRow](Copy-HubSpotHubDbRow): Clones rows in a HubDB table's draft
- [Copy-HubSpotHubDbTable](Copy-HubSpotHubDbTable): Clones a HubDB table
- [Export-HubSpotHubDbTable](Export-HubSpotHubDbTable): Exports a HubDB table to a file
- [Get-HubSpotHubDbRow](Get-HubSpotHubDbRow): Retrieves HubDB table rows
- [Get-HubSpotHubDbTable](Get-HubSpotHubDbTable): Retrieves HubDB tables
- [Import-HubSpotHubDbTable](Import-HubSpotHubDbTable): Imports rows into a HubDB table's draft
- [New-HubSpotHubDbRow](New-HubSpotHubDbRow): Adds rows to a HubDB table's draft
- [New-HubSpotHubDbTable](New-HubSpotHubDbTable): Creates a HubDB table
- [Publish-HubSpotHubDbTable](Publish-HubSpotHubDbTable): Publishes a HubDB table's draft
- [Remove-HubSpotHubDbRow](Remove-HubSpotHubDbRow): Deletes rows from a HubDB table's draft
- [Remove-HubSpotHubDbTable](Remove-HubSpotHubDbTable): Archives a HubDB table, or deletes one of its versions
- [Reset-HubSpotHubDbTableDraft](Reset-HubSpotHubDbTableDraft): Discards a HubDB table's draft changes
- [Set-HubSpotHubDbRow](Set-HubSpotHubDbRow): Updates rows in a HubDB table's draft
- [Set-HubSpotHubDbTable](Set-HubSpotHubDbTable): Updates a HubDB table's draft
- [Unpublish-HubSpotHubDbTable](Unpublish-HubSpotHubDbTable): Unpublishes a HubDB table

## cms/mediabridge
- [Get-HubSpotMediaBridgeEventVisibility](Get-HubSpotMediaBridgeEventVisibility): Retrieves where a media bridge app's events are shown
- [Get-HubSpotMediaBridgeObjectDefinition](Get-HubSpotMediaBridgeObjectDefinition): Retrieves the object type of a media bridge app's media type
- [Get-HubSpotMediaBridgeOEmbedDomain](Get-HubSpotMediaBridgeOEmbedDomain): Retrieves a media bridge app's oEmbed domains
- [New-HubSpotMediaBridgeObjectDefinition](New-HubSpotMediaBridgeObjectDefinition): Creates the media object types of a media bridge app
- [New-HubSpotMediaBridgeOEmbedDomain](New-HubSpotMediaBridgeOEmbedDomain): Adds an oEmbed domain to a media bridge app
- [New-HubSpotMediaBridgeVideoAssociation](New-HubSpotMediaBridgeVideoAssociation): Creates the video association definition of a media bridge app
- [Remove-HubSpotMediaBridgeOEmbedDomain](Remove-HubSpotMediaBridgeOEmbedDomain): Removes an oEmbed domain from a media bridge app
- [Send-HubSpotMediaBridgeEvent](Send-HubSpotMediaBridgeEvent): Records a contact's interaction with a media bridge app's media
- [Set-HubSpotMediaBridge](Set-HubSpotMediaBridge): Sets a media bridge app's name and settings
- [Set-HubSpotMediaBridgeEventVisibility](Set-HubSpotMediaBridgeEventVisibility): Sets where a media bridge app's events are shown
- [Set-HubSpotMediaBridgeOEmbedDomain](Set-HubSpotMediaBridgeOEmbedDomain): Updates an oEmbed domain of a media bridge app

## cms/redirects
- [Get-HubSpotUrlMapping](Get-HubSpotUrlMapping): Retrieves URL mappings
- [Get-HubSpotUrlRedirect](Get-HubSpotUrlRedirect): Retrieves URL redirects
- [New-HubSpotUrlMapping](New-HubSpotUrlMapping): Creates a URL mapping
- [New-HubSpotUrlRedirect](New-HubSpotUrlRedirect): Creates a URL redirect
- [Remove-HubSpotUrlMapping](Remove-HubSpotUrlMapping): Deletes a URL mapping
- [Remove-HubSpotUrlRedirect](Remove-HubSpotUrlRedirect): Deletes a URL redirect
- [Set-HubSpotUrlRedirect](Set-HubSpotUrlRedirect): Updates a URL redirect

## cms/sitesearch
- [Get-HubSpotSiteSearchIndex](Get-HubSpotSiteSearchIndex): Retrieves what site search indexed for a page
- [Search-HubSpotSite](Search-HubSpotSite): Searches the account's website content

## cms/sourcecode
- [Expand-HubSpotSourceCodeArchive](Expand-HubSpotSourceCodeArchive): Extracts a zip file in the CMS developer file system
- [Get-HubSpotSourceCode](Get-HubSpotSourceCode): Downloads a file from the CMS developer file system
- [Get-HubSpotSourceCodeExtraction](Get-HubSpotSourceCodeExtraction): Retrieves the status of a zip extraction
- [Remove-HubSpotSourceCode](Remove-HubSpotSourceCode): Deletes a file or folder from the CMS developer file system
- [Set-HubSpotSourceCode](Set-HubSpotSourceCode): Uploads a file to the CMS developer file system
- [Test-HubSpotSourceCode](Test-HubSpotSourceCode): Validates a file for the CMS developer file system

## commerce
- [Get-HubSpotPaymentAccount](Get-HubSpotPaymentAccount): Retrieves the status of the account's HubSpot payments account

## commerce/paymentlinks
- [Get-HubSpotPaymentLink](Get-HubSpotPaymentLink): Retrieves payment links
- [New-HubSpotPaymentLink](New-HubSpotPaymentLink): Creates a payment link
- [Remove-HubSpotPaymentLink](Remove-HubSpotPaymentLink): Deletes a payment link
- [Set-HubSpotPaymentLink](Set-HubSpotPaymentLink): Updates a payment link

## commerce/pricebooks
- [Add-HubSpotPriceBookItem](Add-HubSpotPriceBookItem): Adds products to a price book
- [Disable-HubSpotPriceBook](Disable-HubSpotPriceBook): Deactivates a price book
- [Enable-HubSpotPriceBook](Enable-HubSpotPriceBook): Activates a price book
- [Get-HubSpotPriceBook](Get-HubSpotPriceBook): Retrieves price books
- [Get-HubSpotPriceBookItem](Get-HubSpotPriceBookItem): Retrieves the items of a price book
- [New-HubSpotPriceBook](New-HubSpotPriceBook): Creates a price book
- [Remove-HubSpotPriceBook](Remove-HubSpotPriceBook): Deletes a price book
- [Remove-HubSpotPriceBookItem](Remove-HubSpotPriceBookItem): Removes items from a price book
- [Set-HubSpotPriceBook](Set-HubSpotPriceBook): Updates a price book
- [Set-HubSpotPriceBookItem](Set-HubSpotPriceBookItem): Updates price book items
- [Test-HubSpotPriceBook](Test-HubSpotPriceBook): Validates a price book

## conversations
- [New-HubSpotVisitorToken](New-HubSpotVisitorToken): Creates a token that identifies a website visitor to the chat widget

## conversations/customchannels
- [Get-HubSpotCustomChannel](Get-HubSpotCustomChannel): Retrieves an app's custom conversation channels
- [Get-HubSpotCustomChannelAccount](Get-HubSpotCustomChannelAccount): Retrieves the accounts connected to a custom channel
- [Get-HubSpotCustomChannelMessage](Get-HubSpotCustomChannelMessage): Retrieves a message of a custom channel
- [New-HubSpotCustomChannel](New-HubSpotCustomChannel): Creates a custom conversation channel for an app
- [New-HubSpotCustomChannelAccount](New-HubSpotCustomChannelAccount): Connects an account of a custom channel to an inbox
- [Remove-HubSpotCustomChannel](Remove-HubSpotCustomChannel): Archives a custom conversation channel
- [Send-HubSpotCustomChannelMessage](Send-HubSpotCustomChannelMessage): Publishes a message of a custom channel into HubSpot
- [Set-HubSpotCustomChannel](Set-HubSpotCustomChannel): Updates a custom conversation channel
- [Set-HubSpotCustomChannelAccount](Set-HubSpotCustomChannelAccount): Updates an account of a custom channel
- [Set-HubSpotCustomChannelMessage](Set-HubSpotCustomChannelMessage): Updates the delivery status of a custom channel message
- [Set-HubSpotCustomChannelStagingToken](Set-HubSpotCustomChannelStagingToken): Completes the account details while a user connects a custom channel account

## conversations/inbox
- [Get-HubSpotConversationActor](Get-HubSpotConversationActor): Retrieves the actors of conversations
- [Get-HubSpotConversationChannel](Get-HubSpotConversationChannel): Retrieves the conversation channels
- [Get-HubSpotConversationChannelAccount](Get-HubSpotConversationChannelAccount): Retrieves the channel accounts connected to inboxes
- [Get-HubSpotConversationInbox](Get-HubSpotConversationInbox): Retrieves the conversation inboxes of the account
- [Get-HubSpotConversationMessage](Get-HubSpotConversationMessage): Retrieves the messages of a conversation thread
- [Get-HubSpotConversationThread](Get-HubSpotConversationThread): Retrieves conversation threads
- [Remove-HubSpotConversationThread](Remove-HubSpotConversationThread): Archives conversation threads
- [Send-HubSpotConversationMessage](Send-HubSpotConversationMessage): Sends a message or adds a comment to a conversation thread
- [Set-HubSpotConversationThread](Set-HubSpotConversationThread): Updates a conversation thread

## crm/associations
- [Get-HubSpotAssociation](Get-HubSpotAssociation): Retrieves the records associated with a CRM record
- [Get-HubSpotAssociationLabel](Get-HubSpotAssociationLabel): Retrieves the association types (labels) between two object types
- [Get-HubSpotAssociationLimit](Get-HubSpotAssociationLimit): Retrieves the limits set on how many records can be associated
- [Invoke-HubSpotAssociationBatch](Invoke-HubSpotAssociationBatch): Creates, reads or removes many associations between two object types in batches
- [New-HubSpotAssociation](New-HubSpotAssociation): Associates two CRM records
- [New-HubSpotAssociationLabel](New-HubSpotAssociationLabel): Creates a custom association label between two object types
- [New-HubSpotAssociationReport](New-HubSpotAssociationReport): Requests a report of records close to the association limits
- [Remove-HubSpotAssociation](Remove-HubSpotAssociation): Removes the associations between two CRM records
- [Remove-HubSpotAssociationLabel](Remove-HubSpotAssociationLabel): Deletes a custom association label
- [Remove-HubSpotAssociationLimit](Remove-HubSpotAssociationLimit): Removes the limit on how many records can be associated with one association type
- [Set-HubSpotAssociationLabel](Set-HubSpotAssociationLabel): Renames a custom association label
- [Set-HubSpotAssociationLimit](Set-HubSpotAssociationLimit): Sets the limit on how many records can be associated with one association type

## crm/calling
- [Get-HubSpotCallTranscript](Get-HubSpotCallTranscript): Retrieves a call transcript
- [New-HubSpotCallTranscript](New-HubSpotCallTranscript): Adds a transcript to a call
- [New-HubSpotInboundCall](New-HubSpotInboundCall): Logs a call received by a calling app
- [Publish-HubSpotCallRecording](Publish-HubSpotCallRecording): Tells HubSpot a call's recording is ready
- [Remove-HubSpotCallTranscript](Remove-HubSpotCallTranscript): Deletes a call transcript

## crm/dealsplits
- [Get-HubSpotDealSplit](Get-HubSpotDealSplit): Retrieves how deals are split between owners
- [Set-HubSpotDealSplit](Set-HubSpotDealSplit): Splits a deal between owners

## crm/exports
- [Get-HubSpotExport](Get-HubSpotExport): Retrieves an export, or its status and download URL
- [Start-HubSpotExport](Start-HubSpotExport): Exports records to a file

## crm/forecasts
- [Get-HubSpotForecastSubmission](Get-HubSpotForecastSubmission): Retrieves forecast submissions
- [Get-HubSpotForecastType](Get-HubSpotForecastType): Retrieves forecast types

## crm/imports
- [Get-HubSpotImport](Get-HubSpotImport): Retrieves imports
- [Get-HubSpotImportError](Get-HubSpotImportError): Retrieves the rows an import could not import
- [New-HubSpotImport](New-HubSpotImport): Imports records from a CSV or Excel file
- [Stop-HubSpotImport](Stop-HubSpotImport): Cancels an import

## crm/limits
- [Get-HubSpotLimit](Get-HubSpotLimit): Retrieves the account's CRM limits and usage

## crm/lists
- [Add-HubSpotListMember](Add-HubSpotListMember): Adds records to a MANUAL or SNAPSHOT list
- [Get-HubSpotList](Get-HubSpotList): Retrieves or searches lists (segments)
- [Get-HubSpotListConversion](Get-HubSpotListConversion): Retrieves when an active list is converted to a static list
- [Get-HubSpotListFolder](Get-HubSpotListFolder): Retrieves list folders
- [Get-HubSpotListHistory](Get-HubSpotListHistory): Retrieves a list's size and edit history
- [Get-HubSpotListIdMapping](Get-HubSpotListIdMapping): Translates legacy list IDs to list IDs
- [Get-HubSpotListMember](Get-HubSpotListMember): Retrieves the members of a list
- [Get-HubSpotListMembership](Get-HubSpotListMembership): Retrieves the lists records are members of
- [New-HubSpotList](New-HubSpotList): Creates a list (segment)
- [New-HubSpotListFolder](New-HubSpotListFolder): Creates a list folder
- [Remove-HubSpotList](Remove-HubSpotList): Deletes a list
- [Remove-HubSpotListConversion](Remove-HubSpotListConversion): Cancels a list's scheduled conversion to a static list
- [Remove-HubSpotListFolder](Remove-HubSpotListFolder): Deletes a list folder
- [Remove-HubSpotListMember](Remove-HubSpotListMember): Removes records from a MANUAL or SNAPSHOT list
- [Restore-HubSpotList](Restore-HubSpotList): Restores a deleted list
- [Set-HubSpotList](Set-HubSpotList): Renames a list, changes its filters or moves it to a folder
- [Set-HubSpotListConversion](Set-HubSpotListConversion): Schedules converting an active list to a static list
- [Set-HubSpotListFolder](Set-HubSpotListFolder): Renames or moves a list folder

## crm/notetaker
- [Get-HubSpotConversationRecap](Get-HubSpotConversationRecap): Retrieves the notetaker's recap of a meeting or call

## crm/objectlibrary
- [Get-HubSpotObjectLibrary](Get-HubSpotObjectLibrary): Retrieves which optional CRM objects are turned on

## crm/objects
- [Get-HubSpotObject](Get-HubSpotObject): Retrieves CRM records of any object type
- [Invoke-HubSpotObjectBatch](Invoke-HubSpotObjectBatch): Creates, reads, updates, upserts or archives many CRM records in batches
- [Merge-HubSpotObject](Merge-HubSpotObject): Merges two CRM records of the same object type
- [New-HubSpotObject](New-HubSpotObject): Creates a CRM record of any object type
- [Remove-HubSpotObject](Remove-HubSpotObject): Archives (deletes) a CRM record of any object type
- [Search-HubSpotObject](Search-HubSpotObject): Searches CRM records of any object type
- [Set-HubSpotObject](Set-HubSpotObject): Updates a CRM record of any object type

## crm/objects/appointments
- [Get-HubSpotAppointment](Get-HubSpotAppointment): Retrieves appointments from HubSpot
- [New-HubSpotAppointment](New-HubSpotAppointment): Creates a record in HubSpot appointments
- [Remove-HubSpotAppointment](Remove-HubSpotAppointment): Archives (deletes) a record in HubSpot appointments
- [Search-HubSpotAppointment](Search-HubSpotAppointment): Searches appointments in HubSpot
- [Set-HubSpotAppointment](Set-HubSpotAppointment): Updates a record in HubSpot appointments

## crm/objects/calls
- [Get-HubSpotCall](Get-HubSpotCall): Retrieves calls from HubSpot
- [New-HubSpotCall](New-HubSpotCall): Creates a record in HubSpot calls
- [Remove-HubSpotCall](Remove-HubSpotCall): Archives (deletes) a record in HubSpot calls
- [Search-HubSpotCall](Search-HubSpotCall): Searches calls in HubSpot
- [Set-HubSpotCall](Set-HubSpotCall): Updates a record in HubSpot calls

## crm/objects/carts
- [Get-HubSpotCart](Get-HubSpotCart): Retrieves carts from HubSpot
- [New-HubSpotCart](New-HubSpotCart): Creates a record in HubSpot carts
- [Remove-HubSpotCart](Remove-HubSpotCart): Archives (deletes) a record in HubSpot carts
- [Search-HubSpotCart](Search-HubSpotCart): Searches carts in HubSpot
- [Set-HubSpotCart](Set-HubSpotCart): Updates a record in HubSpot carts

## crm/objects/commerce_payments
- [Get-HubSpotCommercePayment](Get-HubSpotCommercePayment): Retrieves commerce payments from HubSpot
- [New-HubSpotCommercePayment](New-HubSpotCommercePayment): Creates a record in HubSpot commerce payments
- [Remove-HubSpotCommercePayment](Remove-HubSpotCommercePayment): Archives (deletes) a record in HubSpot commerce payments
- [Search-HubSpotCommercePayment](Search-HubSpotCommercePayment): Searches commerce payments in HubSpot
- [Set-HubSpotCommercePayment](Set-HubSpotCommercePayment): Updates a record in HubSpot commerce payments

## crm/objects/communications
- [Get-HubSpotCommunication](Get-HubSpotCommunication): Retrieves communications (SMS, WhatsApp and LinkedIn messages) from HubSpot
- [New-HubSpotCommunication](New-HubSpotCommunication): Creates a record in HubSpot communications (SMS, WhatsApp and LinkedIn messages)
- [Remove-HubSpotCommunication](Remove-HubSpotCommunication): Archives (deletes) a record in HubSpot communications (SMS, WhatsApp and LinkedIn messages)
- [Search-HubSpotCommunication](Search-HubSpotCommunication): Searches communications (SMS, WhatsApp and LinkedIn messages) in HubSpot
- [Set-HubSpotCommunication](Set-HubSpotCommunication): Updates a record in HubSpot communications (SMS, WhatsApp and LinkedIn messages)

## crm/objects/companies
- [Get-HubSpotCompany](Get-HubSpotCompany): Retrieves companies from HubSpot
- [New-HubSpotCompany](New-HubSpotCompany): Creates a record in HubSpot companies
- [Remove-HubSpotCompany](Remove-HubSpotCompany): Archives (deletes) a record in HubSpot companies
- [Search-HubSpotCompany](Search-HubSpotCompany): Searches companies in HubSpot
- [Set-HubSpotCompany](Set-HubSpotCompany): Updates a record in HubSpot companies

## crm/objects/contacts
- [Get-HubSpotContact](Get-HubSpotContact): Retrieves contacts from HubSpot
- [New-HubSpotContact](New-HubSpotContact): Creates a record in HubSpot contacts
- [Remove-HubSpotContact](Remove-HubSpotContact): Archives (deletes) a record in HubSpot contacts
- [Search-HubSpotContact](Search-HubSpotContact): Searches contacts in HubSpot
- [Set-HubSpotContact](Set-HubSpotContact): Updates a record in HubSpot contacts

## crm/objects/contracts
- [Get-HubSpotContract](Get-HubSpotContract): Retrieves contracts from HubSpot
- [New-HubSpotContract](New-HubSpotContract): Creates a record in HubSpot contracts
- [Remove-HubSpotContract](Remove-HubSpotContract): Archives (deletes) a record in HubSpot contracts
- [Search-HubSpotContract](Search-HubSpotContract): Searches contracts in HubSpot
- [Set-HubSpotContract](Set-HubSpotContract): Updates a record in HubSpot contracts

## crm/objects/courses
- [Get-HubSpotCourse](Get-HubSpotCourse): Retrieves courses from HubSpot
- [New-HubSpotCourse](New-HubSpotCourse): Creates a record in HubSpot courses
- [Remove-HubSpotCourse](Remove-HubSpotCourse): Archives (deletes) a record in HubSpot courses
- [Search-HubSpotCourse](Search-HubSpotCourse): Searches courses in HubSpot
- [Set-HubSpotCourse](Set-HubSpotCourse): Updates a record in HubSpot courses

## crm/objects/deals
- [Get-HubSpotDeal](Get-HubSpotDeal): Retrieves deals from HubSpot
- [New-HubSpotDeal](New-HubSpotDeal): Creates a record in HubSpot deals
- [Remove-HubSpotDeal](Remove-HubSpotDeal): Archives (deletes) a record in HubSpot deals
- [Search-HubSpotDeal](Search-HubSpotDeal): Searches deals in HubSpot
- [Set-HubSpotDeal](Set-HubSpotDeal): Updates a record in HubSpot deals

## crm/objects/discounts
- [Get-HubSpotDiscount](Get-HubSpotDiscount): Retrieves discounts from HubSpot
- [New-HubSpotDiscount](New-HubSpotDiscount): Creates a record in HubSpot discounts
- [Remove-HubSpotDiscount](Remove-HubSpotDiscount): Archives (deletes) a record in HubSpot discounts
- [Search-HubSpotDiscount](Search-HubSpotDiscount): Searches discounts in HubSpot
- [Set-HubSpotDiscount](Set-HubSpotDiscount): Updates a record in HubSpot discounts

## crm/objects/emails
- [Get-HubSpotEmail](Get-HubSpotEmail): Retrieves email engagements from HubSpot
- [New-HubSpotEmail](New-HubSpotEmail): Creates a record in HubSpot email engagements
- [Remove-HubSpotEmail](Remove-HubSpotEmail): Archives (deletes) a record in HubSpot email engagements
- [Search-HubSpotEmail](Search-HubSpotEmail): Searches email engagements in HubSpot
- [Set-HubSpotEmail](Set-HubSpotEmail): Updates a record in HubSpot email engagements

## crm/objects/feedback_submissions
- [Get-HubSpotFeedbackSubmission](Get-HubSpotFeedbackSubmission): Retrieves feedback submissions from HubSpot
- [New-HubSpotFeedbackSubmission](New-HubSpotFeedbackSubmission): Creates a record in HubSpot feedback submissions
- [Remove-HubSpotFeedbackSubmission](Remove-HubSpotFeedbackSubmission): Archives (deletes) a record in HubSpot feedback submissions
- [Search-HubSpotFeedbackSubmission](Search-HubSpotFeedbackSubmission): Searches feedback submissions in HubSpot
- [Set-HubSpotFeedbackSubmission](Set-HubSpotFeedbackSubmission): Updates a record in HubSpot feedback submissions

## crm/objects/fees
- [Get-HubSpotFee](Get-HubSpotFee): Retrieves fees from HubSpot
- [New-HubSpotFee](New-HubSpotFee): Creates a record in HubSpot fees
- [Remove-HubSpotFee](Remove-HubSpotFee): Archives (deletes) a record in HubSpot fees
- [Search-HubSpotFee](Search-HubSpotFee): Searches fees in HubSpot
- [Set-HubSpotFee](Set-HubSpotFee): Updates a record in HubSpot fees

## crm/objects/forecasts
- [Get-HubSpotForecast](Get-HubSpotForecast): Retrieves forecasts from HubSpot
- [Search-HubSpotForecast](Search-HubSpotForecast): Searches forecasts in HubSpot

## crm/objects/goal_targets
- [Get-HubSpotGoalTarget](Get-HubSpotGoalTarget): Retrieves goal targets from HubSpot
- [New-HubSpotGoalTarget](New-HubSpotGoalTarget): Creates a record in HubSpot goal targets
- [Remove-HubSpotGoalTarget](Remove-HubSpotGoalTarget): Archives (deletes) a record in HubSpot goal targets
- [Search-HubSpotGoalTarget](Search-HubSpotGoalTarget): Searches goal targets in HubSpot
- [Set-HubSpotGoalTarget](Set-HubSpotGoalTarget): Updates a record in HubSpot goal targets

## crm/objects/invoices
- [Get-HubSpotInvoice](Get-HubSpotInvoice): Retrieves invoices from HubSpot
- [New-HubSpotInvoice](New-HubSpotInvoice): Creates a record in HubSpot invoices
- [Remove-HubSpotInvoice](Remove-HubSpotInvoice): Archives (deletes) a record in HubSpot invoices
- [Search-HubSpotInvoice](Search-HubSpotInvoice): Searches invoices in HubSpot
- [Set-HubSpotInvoice](Set-HubSpotInvoice): Updates a record in HubSpot invoices

## crm/objects/leads
- [Get-HubSpotLead](Get-HubSpotLead): Retrieves leads from HubSpot
- [New-HubSpotLead](New-HubSpotLead): Creates a record in HubSpot leads
- [Remove-HubSpotLead](Remove-HubSpotLead): Archives (deletes) a record in HubSpot leads
- [Search-HubSpotLead](Search-HubSpotLead): Searches leads in HubSpot
- [Set-HubSpotLead](Set-HubSpotLead): Updates a record in HubSpot leads

## crm/objects/line_items
- [Get-HubSpotLineItem](Get-HubSpotLineItem): Retrieves line items from HubSpot
- [New-HubSpotLineItem](New-HubSpotLineItem): Creates a record in HubSpot line items
- [Remove-HubSpotLineItem](Remove-HubSpotLineItem): Archives (deletes) a record in HubSpot line items
- [Search-HubSpotLineItem](Search-HubSpotLineItem): Searches line items in HubSpot
- [Set-HubSpotLineItem](Set-HubSpotLineItem): Updates a record in HubSpot line items

## crm/objects/listings
- [Get-HubSpotListing](Get-HubSpotListing): Retrieves listings from HubSpot
- [New-HubSpotListing](New-HubSpotListing): Creates a record in HubSpot listings
- [Remove-HubSpotListing](Remove-HubSpotListing): Archives (deletes) a record in HubSpot listings
- [Search-HubSpotListing](Search-HubSpotListing): Searches listings in HubSpot
- [Set-HubSpotListing](Set-HubSpotListing): Updates a record in HubSpot listings

## crm/objects/meetings
- [Get-HubSpotMeeting](Get-HubSpotMeeting): Retrieves meeting engagements from HubSpot
- [New-HubSpotMeeting](New-HubSpotMeeting): Creates a record in HubSpot meeting engagements
- [Remove-HubSpotMeeting](Remove-HubSpotMeeting): Archives (deletes) a record in HubSpot meeting engagements
- [Search-HubSpotMeeting](Search-HubSpotMeeting): Searches meeting engagements in HubSpot
- [Set-HubSpotMeeting](Set-HubSpotMeeting): Updates a record in HubSpot meeting engagements

## crm/objects/notes
- [Get-HubSpotNote](Get-HubSpotNote): Retrieves notes from HubSpot
- [New-HubSpotNote](New-HubSpotNote): Creates a record in HubSpot notes
- [Remove-HubSpotNote](Remove-HubSpotNote): Archives (deletes) a record in HubSpot notes
- [Search-HubSpotNote](Search-HubSpotNote): Searches notes in HubSpot
- [Set-HubSpotNote](Set-HubSpotNote): Updates a record in HubSpot notes

## crm/objects/orders
- [Get-HubSpotOrder](Get-HubSpotOrder): Retrieves orders from HubSpot
- [New-HubSpotOrder](New-HubSpotOrder): Creates a record in HubSpot orders
- [Remove-HubSpotOrder](Remove-HubSpotOrder): Archives (deletes) a record in HubSpot orders
- [Search-HubSpotOrder](Search-HubSpotOrder): Searches orders in HubSpot
- [Set-HubSpotOrder](Set-HubSpotOrder): Updates a record in HubSpot orders

## crm/objects/partner_clients
- [Get-HubSpotPartnerClient](Get-HubSpotPartnerClient): Retrieves partner clients from HubSpot
- [New-HubSpotPartnerClient](New-HubSpotPartnerClient): Creates a record in HubSpot partner clients
- [Remove-HubSpotPartnerClient](Remove-HubSpotPartnerClient): Archives (deletes) a record in HubSpot partner clients
- [Search-HubSpotPartnerClient](Search-HubSpotPartnerClient): Searches partner clients in HubSpot
- [Set-HubSpotPartnerClient](Set-HubSpotPartnerClient): Updates a record in HubSpot partner clients

## crm/objects/partner_services
- [Get-HubSpotPartnerService](Get-HubSpotPartnerService): Retrieves partner services from HubSpot
- [New-HubSpotPartnerService](New-HubSpotPartnerService): Creates a record in HubSpot partner services
- [Remove-HubSpotPartnerService](Remove-HubSpotPartnerService): Archives (deletes) a record in HubSpot partner services
- [Search-HubSpotPartnerService](Search-HubSpotPartnerService): Searches partner services in HubSpot
- [Set-HubSpotPartnerService](Set-HubSpotPartnerService): Updates a record in HubSpot partner services

## crm/objects/postal_mail
- [Get-HubSpotPostalMail](Get-HubSpotPostalMail): Retrieves postal mail engagements from HubSpot
- [New-HubSpotPostalMail](New-HubSpotPostalMail): Creates a record in HubSpot postal mail engagements
- [Remove-HubSpotPostalMail](Remove-HubSpotPostalMail): Archives (deletes) a record in HubSpot postal mail engagements
- [Search-HubSpotPostalMail](Search-HubSpotPostalMail): Searches postal mail engagements in HubSpot
- [Set-HubSpotPostalMail](Set-HubSpotPostalMail): Updates a record in HubSpot postal mail engagements

## crm/objects/products
- [Get-HubSpotProduct](Get-HubSpotProduct): Retrieves products from HubSpot
- [New-HubSpotProduct](New-HubSpotProduct): Creates a record in HubSpot products
- [Remove-HubSpotProduct](Remove-HubSpotProduct): Archives (deletes) a record in HubSpot products
- [Search-HubSpotProduct](Search-HubSpotProduct): Searches products in HubSpot
- [Set-HubSpotProduct](Set-HubSpotProduct): Updates a record in HubSpot products

## crm/objects/projects
- [Get-HubSpotProject](Get-HubSpotProject): Retrieves projects from HubSpot
- [New-HubSpotProject](New-HubSpotProject): Creates a record in HubSpot projects
- [Remove-HubSpotProject](Remove-HubSpotProject): Archives (deletes) a record in HubSpot projects
- [Search-HubSpotProject](Search-HubSpotProject): Searches projects in HubSpot
- [Set-HubSpotProject](Set-HubSpotProject): Updates a record in HubSpot projects

## crm/objects/quotes
- [Get-HubSpotQuote](Get-HubSpotQuote): Retrieves quotes from HubSpot
- [New-HubSpotQuote](New-HubSpotQuote): Creates a record in HubSpot quotes
- [Remove-HubSpotQuote](Remove-HubSpotQuote): Archives (deletes) a record in HubSpot quotes
- [Search-HubSpotQuote](Search-HubSpotQuote): Searches quotes in HubSpot
- [Set-HubSpotQuote](Set-HubSpotQuote): Updates a record in HubSpot quotes

## crm/objects/services
- [Get-HubSpotService](Get-HubSpotService): Retrieves services from HubSpot
- [New-HubSpotService](New-HubSpotService): Creates a record in HubSpot services
- [Remove-HubSpotService](Remove-HubSpotService): Archives (deletes) a record in HubSpot services
- [Search-HubSpotService](Search-HubSpotService): Searches services in HubSpot
- [Set-HubSpotService](Set-HubSpotService): Updates a record in HubSpot services

## crm/objects/subscriptions
- [Get-HubSpotSubscription](Get-HubSpotSubscription): Retrieves commerce subscriptions from HubSpot
- [New-HubSpotSubscription](New-HubSpotSubscription): Creates a record in HubSpot commerce subscriptions
- [Remove-HubSpotSubscription](Remove-HubSpotSubscription): Archives (deletes) a record in HubSpot commerce subscriptions
- [Search-HubSpotSubscription](Search-HubSpotSubscription): Searches commerce subscriptions in HubSpot
- [Set-HubSpotSubscription](Set-HubSpotSubscription): Updates a record in HubSpot commerce subscriptions

## crm/objects/tasks
- [Get-HubSpotTask](Get-HubSpotTask): Retrieves tasks from HubSpot
- [New-HubSpotTask](New-HubSpotTask): Creates a record in HubSpot tasks
- [Remove-HubSpotTask](Remove-HubSpotTask): Archives (deletes) a record in HubSpot tasks
- [Search-HubSpotTask](Search-HubSpotTask): Searches tasks in HubSpot
- [Set-HubSpotTask](Set-HubSpotTask): Updates a record in HubSpot tasks

## crm/objects/taxes
- [Get-HubSpotTax](Get-HubSpotTax): Retrieves taxes from HubSpot
- [New-HubSpotTax](New-HubSpotTax): Creates a record in HubSpot taxes
- [Remove-HubSpotTax](Remove-HubSpotTax): Archives (deletes) a record in HubSpot taxes
- [Search-HubSpotTax](Search-HubSpotTax): Searches taxes in HubSpot
- [Set-HubSpotTax](Set-HubSpotTax): Updates a record in HubSpot taxes

## crm/objects/tickets
- [Get-HubSpotTicket](Get-HubSpotTicket): Retrieves tickets from HubSpot
- [New-HubSpotTicket](New-HubSpotTicket): Creates a record in HubSpot tickets
- [Remove-HubSpotTicket](Remove-HubSpotTicket): Archives (deletes) a record in HubSpot tickets
- [Search-HubSpotTicket](Search-HubSpotTicket): Searches tickets in HubSpot
- [Set-HubSpotTicket](Set-HubSpotTicket): Updates a record in HubSpot tickets

## crm/objects/users
- [Get-HubSpotCrmUser](Get-HubSpotCrmUser): Retrieves CRM user records from HubSpot
- [New-HubSpotCrmUser](New-HubSpotCrmUser): Creates a record in HubSpot CRM user records
- [Remove-HubSpotCrmUser](Remove-HubSpotCrmUser): Archives (deletes) a record in HubSpot CRM user records
- [Search-HubSpotCrmUser](Search-HubSpotCrmUser): Searches CRM user records in HubSpot
- [Set-HubSpotCrmUser](Set-HubSpotCrmUser): Updates a record in HubSpot CRM user records

## crm/owners
- [Get-HubSpotOwner](Get-HubSpotOwner): Retrieves owners

## crm/pipelines
- [Get-HubSpotPipeline](Get-HubSpotPipeline): Retrieves pipelines and their stages
- [Get-HubSpotPipelineApproval](Get-HubSpotPipelineApproval): Retrieves the approval status of a record
- [Get-HubSpotPipelineAudit](Get-HubSpotPipelineAudit): Retrieves the change history of a pipeline or stage
- [Get-HubSpotPipelineRule](Get-HubSpotPipelineRule): Retrieves a pipeline's governance rules
- [Get-HubSpotPipelineStage](Get-HubSpotPipelineStage): Retrieves the stages of a pipeline
- [Get-HubSpotPipelineStagePermission](Get-HubSpotPipelineStagePermission): Retrieves who can move records into each stage of a pipeline
- [New-HubSpotPipeline](New-HubSpotPipeline): Creates a pipeline
- [New-HubSpotPipelineStage](New-HubSpotPipelineStage): Adds a stage to a pipeline
- [Remove-HubSpotPipeline](Remove-HubSpotPipeline): Deletes a pipeline
- [Remove-HubSpotPipelineRule](Remove-HubSpotPipelineRule): Removes a pipeline's governance rules
- [Remove-HubSpotPipelineStage](Remove-HubSpotPipelineStage): Deletes a pipeline stage
- [Set-HubSpotPipeline](Set-HubSpotPipeline): Updates a pipeline
- [Set-HubSpotPipelineRule](Set-HubSpotPipelineRule): Updates a pipeline's governance rules
- [Set-HubSpotPipelineStage](Set-HubSpotPipelineStage): Updates a pipeline stage
- [Set-HubSpotPipelineStagePermission](Set-HubSpotPipelineStagePermission): Sets who can move records into the stages of a pipeline
- [Start-HubSpotPipelineApproval](Start-HubSpotPipelineApproval): Requests approval to move a record into a pipeline's approval stage

## crm/properties
- [Get-HubSpotProperty](Get-HubSpotProperty): Retrieves the property definitions of a CRM object type
- [Get-HubSpotPropertyGroup](Get-HubSpotPropertyGroup): Retrieves the property groups of a CRM object type
- [Get-HubSpotPropertyValidation](Get-HubSpotPropertyValidation): Retrieves the validation rules of CRM properties
- [New-HubSpotProperty](New-HubSpotProperty): Creates a custom property on a CRM object type
- [New-HubSpotPropertyGroup](New-HubSpotPropertyGroup): Creates a property group on a CRM object type
- [Remove-HubSpotProperty](Remove-HubSpotProperty): Archives (deletes) custom properties of a CRM object type
- [Remove-HubSpotPropertyGroup](Remove-HubSpotPropertyGroup): Archives (deletes) a property group of a CRM object type
- [Set-HubSpotProperty](Set-HubSpotProperty): Updates a property definition of a CRM object type
- [Set-HubSpotPropertyGroup](Set-HubSpotPropertyGroup): Updates a property group of a CRM object type
- [Set-HubSpotPropertyValidation](Set-HubSpotPropertyValidation): Sets a validation rule on a CRM property

## crm/schemas
- [Get-HubSpotSchema](Get-HubSpotSchema): Retrieves custom object schemas
- [New-HubSpotSchema](New-HubSpotSchema): Creates a custom object
- [New-HubSpotSchemaAssociation](New-HubSpotSchemaAssociation): Allows a custom object to be associated with another object type
- [Remove-HubSpotSchema](Remove-HubSpotSchema): Deletes a custom object
- [Remove-HubSpotSchemaAssociation](Remove-HubSpotSchemaAssociation): Removes an association definition from a custom object
- [Set-HubSpotSchema](Set-HubSpotSchema): Updates a custom object's definition

## crm/tags
- [Get-HubSpotObjectTag](Get-HubSpotObjectTag): Retrieves record tags
- [New-HubSpotObjectTag](New-HubSpotObjectTag): Creates a record tag
- [Remove-HubSpotObjectTag](Remove-HubSpotObjectTag): Deletes a record tag
- [Set-HubSpotObjectTag](Set-HubSpotObjectTag): Updates a record tag

## crm/taskseries
- [Get-HubSpotTaskSeries](Get-HubSpotTaskSeries): Retrieves a task's repeat schedule
- [New-HubSpotTaskSeries](New-HubSpotTaskSeries): Makes a task repeat
- [Remove-HubSpotTaskSeries](Remove-HubSpotTaskSeries): Stops a task from repeating
- [Set-HubSpotTaskSeries](Set-HubSpotTaskSeries): Changes a task's repeat schedule

## crm/timeline
- [New-HubSpotTimelineEvent](New-HubSpotTimelineEvent): Adds an app's event to a record's timeline
- [Resolve-HubSpotTimelineEventType](Resolve-HubSpotTimelineEventType): Finds the app and event type IDs of a developer project's timeline events

## datastudio
- [Add-HubSpotDataSourceRecord](Add-HubSpotDataSourceRecord): Adds records to a JSON data source
- [Get-HubSpotDataSource](Get-HubSpotDataSource): Retrieves Data Studio data sources
- [New-HubSpotDataSource](New-HubSpotDataSource): Creates a Data Studio data source
- [Remove-HubSpotDataSource](Remove-HubSpotDataSource): Deletes a Data Studio data source
- [Set-HubSpotDataSource](Set-HubSpotDataSource): Renames or replaces a Data Studio data source

## events
- [Get-HubSpotEvent](Get-HubSpotEvent): Retrieves event occurrences of CRM records
- [Get-HubSpotEventDefinition](Get-HubSpotEventDefinition): Retrieves custom event definitions
- [Get-HubSpotEventType](Get-HubSpotEventType): Lists the event types that can be retrieved
- [New-HubSpotEventDefinition](New-HubSpotEventDefinition): Creates a custom event definition
- [New-HubSpotEventDefinitionProperty](New-HubSpotEventDefinitionProperty): Adds a property to a custom event definition
- [Remove-HubSpotEventDefinition](Remove-HubSpotEventDefinition): Deletes a custom event definition
- [Remove-HubSpotEventDefinitionProperty](Remove-HubSpotEventDefinitionProperty): Deletes a property of a custom event definition
- [Send-HubSpotEvent](Send-HubSpotEvent): Sends custom event occurrences
- [Set-HubSpotEventDefinition](Set-HubSpotEventDefinition): Updates a custom event definition
- [Set-HubSpotEventDefinitionProperty](Set-HubSpotEventDefinitionProperty): Updates a property of a custom event definition

## files
- [Get-HubSpotFile](Get-HubSpotFile): Retrieves files from the file manager
- [Get-HubSpotFileFolder](Get-HubSpotFileFolder): Retrieves folders from the file manager
- [Get-HubSpotFileFolderUpdate](Get-HubSpotFileFolderUpdate): Retrieves the status of a background folder update
- [Get-HubSpotFileImport](Get-HubSpotFileImport): Retrieves the status of a file import from a URL
- [Get-HubSpotFileSignedUrl](Get-HubSpotFileSignedUrl): Creates a temporary URL to a private file
- [Import-HubSpotFile](Import-HubSpotFile): Imports a file into the file manager from a URL
- [New-HubSpotFile](New-HubSpotFile): Uploads a file to the file manager
- [New-HubSpotFileFolder](New-HubSpotFileFolder): Creates a folder in the file manager
- [Remove-HubSpotFile](Remove-HubSpotFile): Deletes files from the file manager
- [Remove-HubSpotFileFolder](Remove-HubSpotFileFolder): Deletes a folder from the file manager
- [Save-HubSpotFile](Save-HubSpotFile): Downloads a file from the file manager
- [Set-HubSpotFile](Set-HubSpotFile): Updates a file in the file manager
- [Set-HubSpotFileFolder](Set-HubSpotFileFolder): Renames or moves a folder in the file manager

## marketing/campaigns
- [Add-HubSpotCampaignAsset](Add-HubSpotCampaignAsset): Adds an asset to a campaign
- [Copy-HubSpotCampaign](Copy-HubSpotCampaign): Clones a marketing campaign
- [Get-HubSpotCampaign](Get-HubSpotCampaign): Retrieves marketing campaigns
- [Get-HubSpotCampaignAsset](Get-HubSpotCampaignAsset): Retrieves a campaign's assets
- [Get-HubSpotCampaignAssetType](Get-HubSpotCampaignAssetType): Retrieves the asset types campaigns can have
- [Get-HubSpotCampaignBudget](Get-HubSpotCampaignBudget): Retrieves a campaign's budget and spend
- [Get-HubSpotCampaignCloneStatus](Get-HubSpotCampaignCloneStatus): Retrieves the progress of a campaign clone
- [Get-HubSpotCampaignReport](Get-HubSpotCampaignReport): Retrieves a campaign's metrics, revenue or contacts
- [New-HubSpotCampaign](New-HubSpotCampaign): Creates marketing campaigns
- [New-HubSpotCampaignBudgetItem](New-HubSpotCampaignBudgetItem): Adds a budget or spend item to a campaign
- [Remove-HubSpotCampaign](Remove-HubSpotCampaign): Deletes marketing campaigns
- [Remove-HubSpotCampaignAsset](Remove-HubSpotCampaignAsset): Removes an asset from a campaign
- [Remove-HubSpotCampaignBudgetItem](Remove-HubSpotCampaignBudgetItem): Deletes a campaign's budget or spend item
- [Set-HubSpotCampaign](Set-HubSpotCampaign): Updates marketing campaigns
- [Set-HubSpotCampaignBudgetItem](Set-HubSpotCampaignBudgetItem): Replaces a campaign's budget or spend item

## marketing/emails
- [Copy-HubSpotMarketingEmail](Copy-HubSpotMarketingEmail): Clones a marketing email
- [Get-HubSpotMarketingEmail](Get-HubSpotMarketingEmail): Retrieves marketing emails
- [Get-HubSpotMarketingEmailRevision](Get-HubSpotMarketingEmailRevision): Retrieves a marketing email's revisions
- [Get-HubSpotMarketingEmailStatistic](Get-HubSpotMarketingEmailStatistic): Retrieves marketing email statistics
- [Get-HubSpotSmtpToken](Get-HubSpotSmtpToken): Retrieves transactional email SMTP API tokens
- [New-HubSpotMarketingEmail](New-HubSpotMarketingEmail): Creates a marketing email
- [New-HubSpotMarketingEmailVariation](New-HubSpotMarketingEmailVariation): Creates an A/B test variation of a marketing email
- [New-HubSpotSmtpToken](New-HubSpotSmtpToken): Creates a transactional email SMTP API token
- [Publish-HubSpotMarketingEmail](Publish-HubSpotMarketingEmail): Publishes or sends a marketing email
- [Remove-HubSpotMarketingEmail](Remove-HubSpotMarketingEmail): Deletes a marketing email
- [Remove-HubSpotSmtpToken](Remove-HubSpotSmtpToken): Deletes a transactional email SMTP API token
- [Reset-HubSpotMarketingEmailDraft](Reset-HubSpotMarketingEmailDraft): Discards a marketing email's draft
- [Reset-HubSpotSmtpTokenPassword](Reset-HubSpotSmtpTokenPassword): Resets a transactional email SMTP API token's password
- [Restore-HubSpotMarketingEmailRevision](Restore-HubSpotMarketingEmailRevision): Restores a marketing email to an earlier revision
- [Send-HubSpotMarketingEmail](Send-HubSpotMarketingEmail): Sends a marketing or transactional email to one recipient
- [Set-HubSpotMarketingEmail](Set-HubSpotMarketingEmail): Updates a marketing email
- [Unpublish-HubSpotMarketingEmail](Unpublish-HubSpotMarketingEmail): Unpublishes or cancels a marketing email

## marketing/events
- [Add-HubSpotMarketingEventList](Add-HubSpotMarketingEventList): Associates a list with a marketing event
- [Add-HubSpotMarketingEventParticipant](Add-HubSpotMarketingEventParticipant): Records contacts registering for, attending or cancelling a marketing event
- [Complete-HubSpotMarketingEvent](Complete-HubSpotMarketingEvent): Marks a marketing event as completed
- [Get-HubSpotMarketingEvent](Get-HubSpotMarketingEvent): Retrieves marketing events
- [Get-HubSpotMarketingEventList](Get-HubSpotMarketingEventList): Retrieves the lists associated with a marketing event
- [Get-HubSpotMarketingEventParticipation](Get-HubSpotMarketingEventParticipation): Retrieves marketing event participation
- [Get-HubSpotMarketingEventSetting](Get-HubSpotMarketingEventSetting): Retrieves an app's marketing event settings
- [New-HubSpotMarketingEvent](New-HubSpotMarketingEvent): Creates marketing events
- [Remove-HubSpotMarketingEvent](Remove-HubSpotMarketingEvent): Deletes marketing events
- [Remove-HubSpotMarketingEventList](Remove-HubSpotMarketingEventList): Removes a list's association with a marketing event
- [Set-HubSpotMarketingEvent](Set-HubSpotMarketingEvent): Updates marketing events
- [Set-HubSpotMarketingEventSetting](Set-HubSpotMarketingEventSetting): Sets an app's marketing event settings
- [Stop-HubSpotMarketingEvent](Stop-HubSpotMarketingEvent): Marks a marketing event as cancelled

## marketing/subscriptions
- [Get-HubSpotSubscriptionStatus](Get-HubSpotSubscriptionStatus): Retrieves contacts' email subscription statuses
- [Get-HubSpotSubscriptionType](Get-HubSpotSubscriptionType): Retrieves the account's email subscription types
- [Set-HubSpotSubscriptionStatus](Set-HubSpotSubscriptionStatus): Subscribes or unsubscribes contacts from email subscription types

## scheduler
- [Get-HubSpotMeetingLink](Get-HubSpotMeetingLink): Retrieves meeting scheduler links
- [Get-HubSpotMeetingLinkAvailability](Get-HubSpotMeetingLinkAvailability): Retrieves the free times of a meeting link
- [New-HubSpotCalendarMeeting](New-HubSpotCalendarMeeting): Creates a meeting with an event in the organizer's calendar
- [New-HubSpotMeetingBooking](New-HubSpotMeetingBooking): Books a meeting through a meeting link

## settings/account
- [Get-HubSpotAccount](Get-HubSpotAccount): Retrieves the account's details
- [Get-HubSpotApiUsage](Get-HubSpotApiUsage): Retrieves the account's daily private app API usage
- [Get-HubSpotAuditLog](Get-HubSpotAuditLog): Retrieves the account's audit logs, logins or security activity

## settings/businessunits
- [Get-HubSpotBusinessUnit](Get-HubSpotBusinessUnit): Retrieves the business units (brands) of a user

## settings/currencies
- [Add-HubSpotCurrency](Add-HubSpotCurrency): Adds a currency that uses HubSpot's central exchange rates
- [Get-HubSpotCurrency](Get-HubSpotCurrency): Retrieves currency codes, the company currency or central exchange rate settings
- [Get-HubSpotExchangeRate](Get-HubSpotExchangeRate): Retrieves exchange rates
- [New-HubSpotExchangeRate](New-HubSpotExchangeRate): Adds an exchange rate
- [Set-HubSpotCompanyCurrency](Set-HubSpotCompanyCurrency): Sets the account's company currency
- [Set-HubSpotExchangeRate](Set-HubSpotExchangeRate): Updates an exchange rate
- [Set-HubSpotExchangeRateVisibility](Set-HubSpotExchangeRateVisibility): Shows or hides a currency pair in HubSpot

## settings/ipranges
- [Get-HubSpotIpRange](Get-HubSpotIpRange): Retrieves HubSpot's IP ranges
- [Get-HubSpotIpRangeSubscription](Get-HubSpotIpRangeSubscription): Retrieves the IP range change subscriptions of an app
- [New-HubSpotIpRangeSubscription](New-HubSpotIpRangeSubscription): Subscribes a webhook URL to IP range changes
- [Remove-HubSpotIpRangeSubscription](Remove-HubSpotIpRangeSubscription): Deletes an IP range change subscription
- [Test-HubSpotIpRangeSubscription](Test-HubSpotIpRangeSubscription): Sends a test notification to an IP range change subscription

## settings/taxrates
- [Get-HubSpotTaxRate](Get-HubSpotTaxRate): Retrieves tax rates

## settings/teams
- [Add-HubSpotTeamMember](Add-HubSpotTeamMember): Adds users to a team
- [Get-HubSpotTeam](Get-HubSpotTeam): Retrieves teams
- [Get-HubSpotTeamMember](Get-HubSpotTeamMember): Retrieves the members of a team
- [New-HubSpotTeam](New-HubSpotTeam): Creates a team
- [Remove-HubSpotTeam](Remove-HubSpotTeam): Deletes a team
- [Remove-HubSpotTeamMember](Remove-HubSpotTeamMember): Removes users from a team
- [Set-HubSpotTeam](Set-HubSpotTeam): Renames a team or moves it under another team

## settings/users
- [Get-HubSpotUser](Get-HubSpotUser): Retrieves the account's users
- [Get-HubSpotUserRole](Get-HubSpotUserRole): Retrieves the account's user roles
- [Get-HubSpotUserSeat](Get-HubSpotUserSeat): Retrieves the account's paid seats
- [New-HubSpotUser](New-HubSpotUser): Adds a user to the account
- [Remove-HubSpotUser](Remove-HubSpotUser): Removes a user from the account
- [Set-HubSpotUser](Set-HubSpotUser): Updates a user

## webhooks
- [Get-HubSpotWebhookSetting](Get-HubSpotWebhookSetting): Retrieves an app's webhook settings
- [Get-HubSpotWebhookSubscription](Get-HubSpotWebhookSubscription): Retrieves an app's webhook subscriptions
- [New-HubSpotWebhookSubscription](New-HubSpotWebhookSubscription): Subscribes an app to a webhook event
- [Remove-HubSpotWebhookSetting](Remove-HubSpotWebhookSetting): Deletes an app's webhook settings
- [Remove-HubSpotWebhookSubscription](Remove-HubSpotWebhookSubscription): Deletes an app's webhook subscriptions
- [Set-HubSpotWebhookSetting](Set-HubSpotWebhookSetting): Sets where an app's webhook events are sent
- [Set-HubSpotWebhookSubscription](Set-HubSpotWebhookSubscription): Pauses or resumes an app's webhook subscriptions

## webhooks/journal
- [Get-HubSpotWebhookJournal](Get-HubSpotWebhookJournal): Retrieves entries of an app's webhooks journal
- [Get-HubSpotWebhookJournalFilter](Get-HubSpotWebhookJournalFilter): Retrieves the filters of webhooks journal subscriptions
- [Get-HubSpotWebhookJournalStatus](Get-HubSpotWebhookJournalStatus): Retrieves the status of a webhooks journal snapshot
- [Get-HubSpotWebhookJournalSubscription](Get-HubSpotWebhookJournalSubscription): Retrieves the subscriptions of an app's webhooks journal
- [New-HubSpotWebhookJournalFilter](New-HubSpotWebhookJournalFilter): Adds a filter to a webhooks journal subscription
- [New-HubSpotWebhookSnapshot](New-HubSpotWebhookSnapshot): Adds snapshots of CRM records to an app's webhooks journal
- [Remove-HubSpotWebhookJournalFilter](Remove-HubSpotWebhookJournalFilter): Deletes a filter of a webhooks journal subscription
- [Remove-HubSpotWebhookJournalSubscription](Remove-HubSpotWebhookJournalSubscription): Deletes subscriptions of an app's webhooks journal
- [Set-HubSpotWebhookJournalSubscription](Set-HubSpotWebhookJournalSubscription): Creates or updates a subscription of an app's webhooks journal
