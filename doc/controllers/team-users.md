# Team Users

```csharp
TeamUsersApi teamUsersApi = client.TeamUsersApi;
```

## Class Name

`TeamUsersApi`

## Methods

* [Get Team Users](../../doc/controllers/team-users.md#get-team-users)
* [Post Team User](../../doc/controllers/team-users.md#post-team-user)
* [Get Team User Ids](../../doc/controllers/team-users.md#get-team-user-ids)
* [Get Team User](../../doc/controllers/team-users.md#get-team-user)
* [Put Team User](../../doc/controllers/team-users.md#put-team-user)
* [Put User Merchant Option](../../doc/controllers/team-users.md#put-user-merchant-option)


# Get Team Users

```csharp
GetTeamUsersAsync(
    int? page = null,
    int? perPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | `int?` | Query, Optional | Page number for pagination |
| `perPage` | `int?` | Query, Optional | Number of items per page |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type object.

## Example Usage

```csharp
int? page = 1;
int? perPage = 10;
try
{
    ApiResponse<object> result = await teamUsersApi.GetTeamUsersAsync(
        page,
        perPage
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Post Team User

```csharp
PostTeamUserAsync(
    object body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | `object` | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type object.

## Example Usage

```csharp
object body = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}");
try
{
    ApiResponse<object> result = await teamUsersApi.PostTeamUserAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Team User Ids

```csharp
GetTeamUserIdsAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type List<Guid>.

## Example Usage

```csharp
try
{
    ApiResponse<List<Guid>> result = await teamUsersApi.GetTeamUserIdsAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

## Example Response

```
[
  "98a9d57d-b25d-47f7-9ee0-e94af9b29955"
]
```


# Get Team User

```csharp
GetTeamUserAsync(
    Guid id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type object.

## Example Usage

```csharp
Guid id = new Guid("62f95e70-66c6-461f-9f5b-bc25a310264d");
try
{
    ApiResponse<object> result = await teamUsersApi.GetTeamUserAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Team User

```csharp
PutTeamUserAsync(
    Guid id,
    object body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |
| `body` | `object` | Body, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("b4dd56cd-e3c9-4455-a03d-811da71cf380");
object body = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}");
try
{
    await teamUsersApi.PutTeamUserAsync(
        id,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put User Merchant Option

```csharp
PutUserMerchantOptionAsync(
    Guid id,
    string option,
    object body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |
| `option` | `string` | Template, Required | - |
| `body` | `object` | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("fdadc07a-2012-47ba-a979-74312d647c26");
string option = "string";
try
{
    await teamUsersApi.PutUserMerchantOptionAsync(
        id,
        option
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

