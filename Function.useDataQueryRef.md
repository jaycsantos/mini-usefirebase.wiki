[mini-usefirebase](../wiki/globals) / useDataQueryRef

# Function: useDataQueryRef()

> **useDataQueryRef**(`pathOrRef`: `null` \| `string` \| `Query`, `constraints`: `QueryConstraint` \| `QueryConstraint`[], `options`?: \{ `app`: `string` \| `FirebaseApp`; `database`: `string` \| `Database`; \}): `null` \| `Query`

Defined in: [src/database/useDataQueryRef.ts:34](https://github.com/jaycsantos/mini-usefirebase/blob/e657a8958573346755610c31b967617639e39457/src/database/useDataQueryRef.ts#L34)

Hook to obtain a Firebase Database Query with filter/limit constraints.

## Parameters

| Parameter           | Type                                                                        | Description                                                                                |
| ------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| `pathOrRef`         | `null` \| `string` \| `Query`                                               | The path to the database location or an existing reference.                                |
| `constraints`       | `QueryConstraint` \| `QueryConstraint`[]                                    | Single or array of query constraints to apply (e.g., orderByChild, limitToFirst, equalTo). |
| `options`?          | \{ `app`: `string` \| `FirebaseApp`; `database`: `string` \| `Database`; \} |                                                                                            |
| `options.app`?      | `string` \| `FirebaseApp`                                                   | Firebase App instance or app name                                                          |
| `options.database`? | `string` \| `Database`                                                      | firebase database instance to use or database url                                          |

## Returns

`null` \| `Query`

A memoized Query reference that only updates when the reference query or constraints changes.

## Example

```typescript
const usersQuery = useDataQueryRef(
  'users',
  [orderByChild('age'), limitToFirst(10)]
);
const {snapshot, isLoading, error} = useData(usersQuery);

return <>{isLoading ? '...' : snapshot?.val()}</>;
```

## See

- [useData](../wiki/Function.useData)
- [useDataRef](../wiki/Function.useDataRef)
