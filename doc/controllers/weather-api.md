# Weather API

```csharp
WeatherAPIController weatherAPIController = client.WeatherAPIController;
```

## Class Name

`WeatherAPIController`

## Methods

* [Current Conditions](../../doc/controllers/weather-api.md#current-conditions)
* [Forecast Days](../../doc/controllers/weather-api.md#forecast-days)
* [Forecast Hours](../../doc/controllers/weather-api.md#forecast-hours)
* [History Hours](../../doc/controllers/weather-api.md#history-hours)


# Current Conditions

```csharp
CurrentConditionsAsync(
    string locationLatitude,
    string locationLongitude,
    string unitsSystem,
    string languageCode)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `locationLatitude` | `string` | Query, Required | Required. The latitude for the location where weather is being requested |
| `locationLongitude` | `string` | Query, Required | Required. The longitude for the location where weather is being requested |
| `unitsSystem` | `string` | Query, Required | Optional. The units system to use for the returned weather conditions. If not provided, the returned weather conditions will be in the metric system (default = METRIC). |
| `languageCode` | `string` | Query, Required | Optional. Allows the client to choose the language for the response. If data cannot be provided for that language, the API uses the closest match. Allowed values rely on the IETF BCP-47 standard. The default value is "en". |

## Response Type

`Task<dynamic>`

## Example Usage

```csharp
string locationLatitude = "<number>";
string locationLongitude = "<number>";
string unitsSystem = "<enum>";
string languageCode = "<string>";
try
{
    dynamic result = await weatherAPIController.CurrentConditionsAsync(
        locationLatitude,
        locationLongitude,
        unitsSystem,
        languageCode
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Forecast Days

```csharp
ForecastDaysAsync(
    string locationLatitude,
    string locationLongitude,
    string pageSize,
    string pageToken,
    string days,
    string languageCode)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `locationLatitude` | `string` | Query, Required | Required. The latitude to get the daily forecast for the requested location. |
| `locationLongitude` | `string` | Query, Required | Required. The longitude to get the daily forecast for the requested location. |
| `pageSize` | `string` | Query, Required | Optional. The maximum number of daily forecast records to return per page - a value from 1 to 10 (inclusive). The default value is 5. |
| `pageToken` | `string` | Query, Required | Optional. A page token received from a previous request. It is used to retrieve the subsequent page. |
| `days` | `string` | Query, Required | Optional. Limits the amount of total days to fetch starting from the current day - a value from 1 to 10 (inclusive). The default value is the maximum allowed value of 10. |
| `languageCode` | `string` | Query, Required | Optional. Allows the client to choose the language for the response. If data cannot be provided for that language, the API uses the closest match. Allowed values rely on the IETF BCP-47 standard. The default value is "en". |

## Response Type

`Task<dynamic>`

## Example Usage

```csharp
string locationLatitude = "<number>";
string locationLongitude = "<number>";
string pageSize = "<integer>";
string pageToken = "<string>";
string days = "<integer>";
string languageCode = "<string>";
try
{
    dynamic result = await weatherAPIController.ForecastDaysAsync(
        locationLatitude,
        locationLongitude,
        pageSize,
        pageToken,
        days,
        languageCode
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Forecast Hours

```csharp
ForecastHoursAsync(
    string locationLatitude,
    string locationLongitude,
    string unitsSystem,
    string pageSize,
    string pageToken,
    string days,
    string languageCode)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `locationLatitude` | `string` | Query, Required | Required. The latitude to get the daily forecast for the requested location. |
| `locationLongitude` | `string` | Query, Required | Required. The longitude to get the daily forecast for the requested location. |
| `unitsSystem` | `string` | Query, Required | Optional. The units system to use for the returned weather conditions. If not provided, the returned weather conditions will be in the metric system (default = METRIC). |
| `pageSize` | `string` | Query, Required | Optional. The maximum number of hourly forecast records to return per page - a value from 1 to 24 (inclusive). The default is the maximum allowed value of 24. |
| `pageToken` | `string` | Query, Required | Optional. A page token received from a previous request. It is used to retrieve the subsequent page. |
| `days` | `string` | Query, Required | Optional. Limits the amount of total hours to fetch starting from the current hour - a value from 1 to 240 (inclusive). The default is the maximum allowed value of 240. |
| `languageCode` | `string` | Query, Required | Optional. Allows the client to choose the language for the response. If data cannot be provided for that language, the API uses the closest match. Allowed values rely on the IETF BCP-47 standard. The default value is "en". |

## Response Type

`Task<dynamic>`

## Example Usage

```csharp
string locationLatitude = "<number>";
string locationLongitude = "<number>";
string unitsSystem = "<enum>";
string pageSize = "<integer>";
string pageToken = "<string>";
string days = "<integer>";
string languageCode = "<string>";
try
{
    dynamic result = await weatherAPIController.ForecastHoursAsync(
        locationLatitude,
        locationLongitude,
        unitsSystem,
        pageSize,
        pageToken,
        days,
        languageCode
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# History Hours

```csharp
HistoryHoursAsync(
    string locationLatitude,
    string locationLongitude,
    string unitsSystem,
    string pageSize,
    string pageToken,
    string hours,
    string languageCode)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `locationLatitude` | `string` | Query, Required | Required. The latitude to get the daily forecast for the requested location. |
| `locationLongitude` | `string` | Query, Required | Required. The longitude to get the daily forecast for the requested location. |
| `unitsSystem` | `string` | Query, Required | Optional. The units system to use for the returned weather conditions. If not provided, the returned weather conditions will be in the metric system (default = METRIC). |
| `pageSize` | `string` | Query, Required | Optional. The maximum number of hourly historical records to return per page - a value from 1 to 24 (inclusive). The default is the maximum allowed value of 24. |
| `pageToken` | `string` | Query, Required | Optional. A page token received from a previous request. It is used to retrieve the subsequent page. |
| `hours` | `string` | Query, Required | Optional. Limits the amount of total hours to fetch starting from the last hour - a from 1 to 24 (inclusive). The default is the maximum allowed value of 24. |
| `languageCode` | `string` | Query, Required | Optional. Allows the client to choose the language for the response. If data cannot be provided for that language, the API uses the closest match. Allowed values rely on the IETF BCP-47 standard. The default value is "en". |

## Response Type

`Task<dynamic>`

## Example Usage

```csharp
string locationLatitude = "<number>";
string locationLongitude = "<number>";
string unitsSystem = "<enum>";
string pageSize = "<integer>";
string pageToken = "<string>";
string hours = "<integer>";
string languageCode = "<string>";
try
{
    dynamic result = await weatherAPIController.HistoryHoursAsync(
        locationLatitude,
        locationLongitude,
        unitsSystem,
        pageSize,
        pageToken,
        hours,
        languageCode
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

