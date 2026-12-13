# Meetings scheduler

Meeting links are made in HubSpot (Library > Meetings scheduler). Their free times can be read and booked through the API.

```powershell
$Link = Get-HubSpotMeetingLink -Type PERSONAL_LINK | Select-Object -First 1
Get-HubSpotMeetingLinkAvailability -Slug $Link.slug -TimeZone Europe/London
New-HubSpotMeetingBooking -Slug $Link.slug -StartTime '2026-12-15 10:00' -Duration 30 -Email maria@example.com -FirstName Maria -LastName Garcia

# A meeting in the organizer's connected calendar
New-HubSpotCalendarMeeting -OrganizerUserId 51005861 -OwnerId 51005861 -Title 'Kick-off' -StartTime '2026-12-15 10:00' -EndTime '2026-12-15 10:30' -TimeZone Europe/London
```
