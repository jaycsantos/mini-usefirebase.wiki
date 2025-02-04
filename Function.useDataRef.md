[mini-usefirebase](../wiki/globals) / useDataRef

# Function: useDataRef()

> **useDataRef**(`refOrPath`: `null` \| `string` \| `DatabaseReference` \| `Query`, `options`?: \{ `app`: `string` \| `FirebaseApp`; `database`: `string` \| `Database`; \}): `DatabaseReference` \| `Query` \| `null`

Defined in: [src/database/useDataRef.ts:23](https://github.com/jaycsantos/mini-usefirebase/blob/55c0d106250c824a0939982e5f2868901760a80f/src/database/useDataRef.ts#L23)

Hook to obtain a Firebase Database Reference or Query instance.

## Parameters

| Parameter           | Type                                                                        | Description                                                                                                                                                                                                                                                                     |
| ------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `refOrPath`         | `null` \| `string` \| `DatabaseReference` \| `Query`                        | The path to the data location or an existing DatabaseReference/Query object. If a string is provided, it will be converted to a DatabaseReference. If an empty string is provided, it will return null. If a DatabaseReference or Query is provided, it will be returned as is. |
| `options`?          | \{ `app`: `string` \| `FirebaseApp`; `database`: `string` \| `Database`; \} |                                                                                                                                                                                                                                                                                 |
| `options.app`?      | `string` \| `FirebaseApp`                                                   | Firebase App instance or app name                                                                                                                                                                                                                                               |
| `options.database`? | `string` \| `Database`                                                      | firebase database instance to use or database url                                                                                                                                                                                                                               |

## Returns

`DatabaseReference` \| `Query` \| `null`

A memoized Database Reference or Query instance, or null.

## See

- [useData](../wiki/Function.useData)
