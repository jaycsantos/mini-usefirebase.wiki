[mini-usefirebase](../wiki/globals) / useCollRef

# Function: useCollRef()

> **useCollRef**\<`T`, `R`\>(`refOrName`: `null` \| `string` \| `Query`\<`R`\>, `constraints`?: `QueryConstraint` \| `QueryConstraint`[], `options`?: \{ `app`: `string` \| `FirebaseApp`; `cache`: [`RefCache`](../wiki/Enumeration.RefCache); `converter`: `FirestoreDataConverter`\<`T`\>; `firestore`: `Firestore`; \}): `Query`\<`T`\> \| `null`

Defined in: [src/firestore/useCollRef.ts:44](https://github.com/jaycsantos/mini-usefirebase/blob/2190991fc3eeedf92144a36f0e9a15ad3a55c5a2/src/firestore/useCollRef.ts#L44)

A React hook that creates and memoizes a Firestore collection reference with query constraints.

## Type Parameters

| Type Parameter | Default type   | Description                                                                      |
| -------------- | -------------- | -------------------------------------------------------------------------------- |
| `T`            | `DocumentData` | The type of document data. Defaults to DocumentData if no converter is provided. |
| `R`            | `DocumentData` | -                                                                                |

## Parameters

| Parameter            | Type                                                                                                                                                            | Description                                                                                  |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `refOrName`          | `null` \| `string` \| `Query`\<`R`\>                                                                                                                            | Collection path string or a Firestore Query or Collection instance                           |
| `constraints`?       | `QueryConstraint` \| `QueryConstraint`[]                                                                                                                        | Single or an array of query constraints                                                      |
| `options`?           | \{ `app`: `string` \| `FirebaseApp`; `cache`: [`RefCache`](../wiki/Enumeration.RefCache); `converter`: `FirestoreDataConverter`\<`T`\>; `firestore`: `Firestore`; \} | Hook options                                                                                 |
| `options.app`?       | `string` \| `FirebaseApp`                                                                                                                                       | Firebase App instance or app name                                                            |
| `options.cache`?     | [`RefCache`](../wiki/Enumeration.RefCache)                                                                                                                           | The cache strategy to use for listening or fetching Firestore data. Defaults to "liveServer" |
| `options.converter`? | `FirestoreDataConverter`\<`T`\>                                                                                                                                 | Data converter for the document reference.                                                   |
| `options.firestore`? | `Firestore`                                                                                                                                                     | Firestore instance                                                                           |

## Returns

`Query`\<`T`\> \| `null`

A memoized Query object that represents the collection with applied constraints. The same
reference is returned unless the path or original reference changes (compared using `queryEqual`)

## Example

```typescript
// Using with collection path
const query = useCollRef('users', where('age', '>', 18));

// Using with multiple constraints
const query = useCollRef('users', [where('age', '>', 18), orderBy('name')]);
```

## See

- [useColl](../wiki/Function.useColl)
- [useDocRef](../wiki/Function.useDocRef)
