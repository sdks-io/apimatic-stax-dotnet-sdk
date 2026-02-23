# User Admin

```csharp
UserAdminApi userAdminApi = client.UserAdminApi;
```

## Class Name

`UserAdminApi`

## Methods

* [Admin Get Users](../../doc/controllers/user-admin.md#admin-get-users)
* [Admin Post User](../../doc/controllers/user-admin.md#admin-post-user)
* [Admin Get User](../../doc/controllers/user-admin.md#admin-get-user)
* [Admin Put User](../../doc/controllers/user-admin.md#admin-put-user)
* [Admin Delete User](../../doc/controllers/user-admin.md#admin-delete-user)
* [Admin Put Resend Verification](../../doc/controllers/user-admin.md#admin-put-resend-verification)
* [Admin Restore User](../../doc/controllers/user-admin.md#admin-restore-user)
* [Admin Get Weekly Summaries](../../doc/controllers/user-admin.md#admin-get-weekly-summaries)


# Admin Get Users

```csharp
AdminGetUsersAsync()
```

## Response Type

`Task`

## Example Usage

```csharp
try
{
    await userAdminApi.AdminGetUsersAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Admin Post User

```csharp
AdminPostUserAsync(
    object body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | `object` | Body, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
object body = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}");
try
{
    await userAdminApi.AdminPostUserAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Admin Get User

```csharp
AdminGetUserAsync(
    Guid id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("19037bb1-2d76-4602-8296-4c8e617e6d08");
try
{
    await userAdminApi.AdminGetUserAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Admin Put User

```csharp
AdminPutUserAsync(
    Guid id,
    object body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |
| `body` | `object` | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("5eab8ad9-01f2-43a9-94a5-fa1f2f654acd");
try
{
    await userAdminApi.AdminPutUserAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Admin Delete User

```csharp
AdminDeleteUserAsync(
    Guid id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("8ea20e7d-3c45-4edb-8207-c52aace36cad");
try
{
    await userAdminApi.AdminDeleteUserAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Admin Put Resend Verification

```csharp
AdminPutResendVerificationAsync(
    Guid id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("64d753e3-8971-4fb8-83fd-22d2ade37377");
try
{
    await userAdminApi.AdminPutResendVerificationAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Admin Restore User

```csharp
AdminRestoreUserAsync(
    Guid id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("d731918f-8f1f-4b2e-bc4e-602166dac094");
try
{
    await userAdminApi.AdminRestoreUserAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Admin Get Weekly Summaries

```csharp
AdminGetWeeklySummariesAsync(
    Guid id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("8fe67a3e-a425-462c-b6e5-5407166abdae");
try
{
    await userAdminApi.AdminGetWeeklySummariesAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

