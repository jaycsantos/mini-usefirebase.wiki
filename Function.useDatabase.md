[mini-usefirebase](../wiki/globals) / useDatabase

# Function: useDatabase()

> **useDatabase**(`options`?: \{ `app`: `string` \| `FirebaseApp`; `database`: `string` \| `Database`; \}): `Database`

Defined in: [src/database/useDatabase.ts:27](https://github.com/jaycsantos/mini-usefirebase/blob/2190991fc3eeedf92144a36f0e9a15ad3a55c5a2/src/database/useDatabase.ts#L27)

Hook to get Firebase Realtime Database instance

## Parameters

| Parameter           | Type                                                                        | Description                                       |
| ------------------- | --------------------------------------------------------------------------- | ------------------------------------------------- |
| `options`?          | \{ `app`: `string` \| `FirebaseApp`; `database`: `string` \| `Database`; \} |                                                   |
| `options.app`?      | `string` \| `FirebaseApp`                                                   | Firebase App instance or app name                 |
| `options.database`? | `string` \| `Database`                                                      | firebase database instance to use or database url |

## Returns

`Database`

Firebase Realtime Database instance

## Example

```typescript
const db = useDatabase();
```

With a custom database URL

```typescript
const db = useDatabase({ database: 'https://your-db.firebaseio.com' });
```
