[mini-usefirebase](../wiki/globals) / useData

# Function: useData()

> **useData**(`pathOrRef`: `null` \| `string` \| `DatabaseReference` \| `Query`, `options`?: \{ `app`: `string` \| `FirebaseApp`; `database`: `string` \| `Database`; `onlyOnce`: `boolean`; \}): \{ `error`: `null` \| `Error`; `isLoading`: `boolean`; `retry`: () => `void`; `snapshot`: `null` \| `DataSnapshot`; \}

Defined in: [src/database/useData.ts:31](https://github.com/jaycsantos/mini-usefirebase/blob/e657a8958573346755610c31b967617639e39457/src/database/useData.ts#L31)

Hook to retrieve and subscribe to a Firebase Realtime Database object value.

## Parameters

| Parameter           | Type                                                                                               | Description                                                |
| ------------------- | -------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| `pathOrRef`         | `null` \| `string` \| `DatabaseReference` \| `Query`                                               | The path or reference to the database location             |
| `options`?          | \{ `app`: `string` \| `FirebaseApp`; `database`: `string` \| `Database`; `onlyOnce`: `boolean`; \} | Optional configuration object:                             |
| `options.app`?      | `string` \| `FirebaseApp`                                                                          | Firebase App instance or app name                          |
| `options.database`? | `string` \| `Database`                                                                             | firebase database instance to use or database url          |
| `options.onlyOnce`? | `boolean`                                                                                          | Whether to remove the listener after its first invocation. |

## Returns

\{ `error`: `null` \| `Error`; `isLoading`: `boolean`; `retry`: () => `void`; `snapshot`: `null` \| `DataSnapshot`; \}

An object containing:

- snapshot: The current DataSnapshot containing the data
- error: Any error that occurred during the operation
- isLoading: Boolean indicating if the initial data fetch is in progress
- retry: Function to retry the operation if it failed

| Name                               | Type                     | Defined in                                                                                                                                             |
| ---------------------------------- | ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| <a id="error"></a> `error`         | `null` \| `Error`        | [src/database/useData.ts:60](https://github.com/jaycsantos/mini-usefirebase/blob/e657a8958573346755610c31b967617639e39457/src/database/useData.ts#L60) |
| <a id="isloading"></a> `isLoading` | `boolean`                | [src/database/useData.ts:60](https://github.com/jaycsantos/mini-usefirebase/blob/e657a8958573346755610c31b967617639e39457/src/database/useData.ts#L60) |
| <a id="retry"></a> `retry`         | () => `void`             | [src/database/useData.ts:60](https://github.com/jaycsantos/mini-usefirebase/blob/e657a8958573346755610c31b967617639e39457/src/database/useData.ts#L60) |
| <a id="snapshot"></a> `snapshot`   | `null` \| `DataSnapshot` | [src/database/useData.ts:60](https://github.com/jaycsantos/mini-usefirebase/blob/e657a8958573346755610c31b967617639e39457/src/database/useData.ts#L60) |

## Example

```typescript
const { snapshot, error, isLoading } = useData('users/123');
const userData = snapshot?.val();
```
