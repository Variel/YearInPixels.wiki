Year In Pixels API Reference

# 0. Basic Client Setup

* Session: Use cookie to preserve current login session and device info
* POST Data: Use application/x-www-form-urlencoded content type and spec


# 1. Get Calendar Data

* End Point: `GET /api/calendars/{calendar-id}`
* Parameters
 * {calendar-id}: ID of the calendar to get data
* Response: Calendar Object
```javascript
// Calendar Object
{
  "id": String, // ID of calendar
  "title": String, // Name of calendar,
  "year": String, // Year of calendar,
  "options": Object[], // Array of Option Objects
  "dayLogs": Object[], // Array of Day Log Objects (index-sensitive data)
  "ownerId": Number, // ID of the owner of calendar
  "ownerDeviceId": String, // ID of the device which the calendar is created in
  "isPrivate": Boolean, // Whether the calendar is private (can approach via link only) or public (can approach via not only link but also see random calendar feature)
  "sharingOption": Number, // Indicates calendar's sharing options (can view, can comment, can collaborate, can do nothing)
}

// Option Object
{
  "color": String, // background color of the option
  "label": String, // Supplementary text for show what the option means
}

// Day Log Object
{
  "month": Number, // Month of the log
  "day": Number, // Day of the log,
  "option": Number?, // Selected option index
  "note": String, // Note for the log
}
```


# 2. Create Calendar

* End Point: `GET /home/create`
* Parameters
 * title: Title of the calendar,
 * year: Year of the calendar (default: current year)
* Response: Calendar Object
```javascript
// Calendar Object
{

# 1. Anonymous Editing

* YIP supports anonymous editing
* 