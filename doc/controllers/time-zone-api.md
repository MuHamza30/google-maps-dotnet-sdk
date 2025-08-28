# Time Zone API

```csharp
TimeZoneAPIController timeZoneAPIController = client.TimeZoneAPIController;
```

## Class Name

`TimeZoneAPIController`


# Timezone

The Time Zone API provides a simple interface to request the time zone for locations on the surface of the earth, as well as the time offset from UTC for each of those locations. You request the time zone information for a specific latitude/longitude pair and date. The API returns the name of that time zone, the time offset from UTC, and the daylight savings offset.

```csharp
TimezoneAsync(
    string location,
    string timestamp,
    string accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `location` | `string` | Query, Required | (Required) A comma-separated latitude,longitude tuple, `location=39.6034810,-119.6822510`, representing the location to look up. |
| `timestamp` | `string` | Query, Required | (Required) The desired time as seconds since midnight, January 1, 1970 UTC. The Time Zone API uses the `timestamp` to determine whether or not Daylight Savings should be applied, based on the time zone of the `location`.<br><br>Note that the API does not take historical time zones into account. That is, if you specify a past timestamp, the API does not take into account the possibility that the location was previously in a different time zone. |
| `accept` | `string` | Header, Required | - |

## Response Type

[`Task<Models.M200OK46>`](../../doc/models/m200-ok46.md)

## Example Usage

```csharp
string location = "<string>";
string timestamp = "<number>";
string accept = "application/json";
try
{
    M200OK46 result = await timeZoneAPIController.TimezoneAsync(
        location,
        timestamp,
        accept
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Example Response *(as JSON)*

```json
{
  "dstOffset": 0,
  "rawOffset": -28800,
  "status": "OK",
  "timeZoneId": "America/Los_Angeles",
  "timeZoneName": "Pacific Standard Time"
}
```

