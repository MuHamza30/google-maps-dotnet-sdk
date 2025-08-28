
# Custom Query Parameter



Documentation for accessing and setting credentials for apiKey.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| key | `string` | - | `Key` | `Key` |



**Note:** Auth credentials can be set using `CustomQueryAuthenticationCredentials` in the client builder and accessed through `CustomQueryAuthenticationCredentials` method in the client instance.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```csharp
using GoogleMapsPlatformCoreAPIs.Standard;
using GoogleMapsPlatformCoreAPIs.Standard.Authentication;

namespace ConsoleApp;

GoogleMapsPlatformCoreAPIsClient client = new GoogleMapsPlatformCoreAPIsClient.Builder()
    .CustomQueryAuthenticationCredentials(
        new CustomQueryAuthenticationModel.Builder(
            "key"
        )
        .Build())
    .Build();
```


