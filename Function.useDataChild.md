[mini-usefirebase](../wiki/globals) / useDataChild

# Function: useDataChild()

> **useDataChild**(`pathOrRef`: `null` \| `string` \| `DatabaseReference` \| `Query`, `options`: \{ `app`: `string` \| `FirebaseApp`; `database`: `string` \| `Database`; `onAdd`: (`snapshot`: `DataSnapshot`, `previousChildName`?: `null` \| `string`) => `void`; `onChange`: (`snapshot`: `DataSnapshot`, `previousChildName`?: `null` \| `string`) => `void`; `onError`: (`e`: `unknown`) => `void`; `onMove`: (`snapshot`: `DataSnapshot`, `previousChildName`?: `null` \| `string`) => `void`; `onRemove`: (`snapshot`: `DataSnapshot`) => `void`; \}): `void`

Defined in: [src/database/useDataChild.ts:55](https://github.com/jaycsantos/mini-usefirebase/blob/55c0d106250c824a0939982e5f2868901760a80f/src/database/useDataChild.ts#L55)

A hook to monitor child events on a Firebase Realtime Database reference.

## Parameters

| Parameter           | Type                                                                                                                                                                                                                                                                                                                                                                                                                                                        | Description                                               |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| `pathOrRef`         | `null` \| `string` \| `DatabaseReference` \| `Query`                                                                                                                                                                                                                                                                                                                                                                                                        | The path string, DatabaseReference, or Query to listen to |
| `options`           | \{ `app`: `string` \| `FirebaseApp`; `database`: `string` \| `Database`; `onAdd`: (`snapshot`: `DataSnapshot`, `previousChildName`?: `null` \| `string`) => `void`; `onChange`: (`snapshot`: `DataSnapshot`, `previousChildName`?: `null` \| `string`) => `void`; `onError`: (`e`: `unknown`) => `void`; `onMove`: (`snapshot`: `DataSnapshot`, `previousChildName`?: `null` \| `string`) => `void`; `onRemove`: (`snapshot`: `DataSnapshot`) => `void`; \} | Configuration object for child event callbacks            |
| `options.app`?      | `string` \| `FirebaseApp`                                                                                                                                                                                                                                                                                                                                                                                                                                   | Firebase App instance or app name                         |
| `options.database`? | `string` \| `Database`                                                                                                                                                                                                                                                                                                                                                                                                                                      | firebase database instance to use or database url         |
| `options.onAdd`?    | (`snapshot`: `DataSnapshot`, `previousChildName`?: `null` \| `string`) => `void`                                                                                                                                                                                                                                                                                                                                                                            | Callback when a child is added                            |
| `options.onChange`? | (`snapshot`: `DataSnapshot`, `previousChildName`?: `null` \| `string`) => `void`                                                                                                                                                                                                                                                                                                                                                                            | Callback when a child is changed                          |
| `options.onError`   | (`e`: `unknown`) => `void`                                                                                                                                                                                                                                                                                                                                                                                                                                  | callback on error events                                  |
| `options.onMove`?   | (`snapshot`: `DataSnapshot`, `previousChildName`?: `null` \| `string`) => `void`                                                                                                                                                                                                                                                                                                                                                                            | Callback when a child changes position                    |
| `options.onRemove`? | (`snapshot`: `DataSnapshot`) => `void`                                                                                                                                                                                                                                                                                                                                                                                                                      | Callback when a child is removed                          |

## Returns

`void`

## Example

```typescript
useDataChild('users', {
  onAdd: (snapshot) => console.log('Child added:', snapshot.val()),
  onChange: (snapshot) => console.log('Child changed:', snapshot.val()),
  onRemove: (snapshot) => console.log('Child removed:', snapshot.val()),
});
```
