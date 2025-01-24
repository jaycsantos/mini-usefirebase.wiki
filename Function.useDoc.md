[mini-usefirebase](../wiki/globals) / useDoc

# Function: useDoc()

> **useDoc**\<`T`, `R`\>(`pathOrRef`: `string` \| `DocumentReference`\<`R`\>, `options`?: \{ `app`: `FirebaseApp`; `cache`: [`RefCache`](../wiki/Enumeration.RefCache); `converter`: `FirestoreDataConverter`\<`T`\>; `db`: `Firestore`; \}): [`RefResult`](../wiki/Interface.RefResult)\<`T`, `DocumentSnapshot`\<`T`\>\>

Defined in: [src/firestore/useDoc.ts:58](https://github.com/jaycsantos/mini-usefirebase/blob/909ea4afd0624c2c72fd2a8611349ffa5b1cbf55/src/firestore/useDoc.ts#L58)

Hook to fetch or subscribe to a Firestore document.

Internally uses [useDocRef](../wiki/Function.useDocRef) to memoize the DocumentReference.

## Type Parameters

| Type Parameter | Default type   | Description                                                                  |
| -------------- | -------------- | ---------------------------------------------------------------------------- |
| `T`            | `DocumentData` | The type of document data. Defaults to DocumentData if no converter is used. |
| `R`            | `DocumentData` | -                                                                            |

## Parameters

| Parameter            | Type                                                                                                                                         | Description                                                                                  |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `pathOrRef`          | `string` \| `DocumentReference`\<`R`\>                                                                                                       | String path to the document or a DocumentReference                                           |
| `options`?           | \{ `app`: `FirebaseApp`; `cache`: [`RefCache`](../wiki/Enumeration.RefCache); `converter`: `FirestoreDataConverter`\<`T`\>; `db`: `Firestore`; \} | Hook options                                                                                 |
| `options.app`?       | `FirebaseApp`                                                                                                                                | The Firebase application instance                                                            |
| `options.cache`?     | [`RefCache`](../wiki/Enumeration.RefCache)                                                                                                        | The cache strategy to use for listening or fetching Firestore data. Defaults to "liveServer" |
| `options.converter`? | `FirestoreDataConverter`\<`T`\>                                                                                                              | Data converter for the document reference.                                                   |
| `options.db`?        | `Firestore`                                                                                                                                  | The Firestore instance                                                                       |

## Returns

[`RefResult`](../wiki/Interface.RefResult)\<`T`, `DocumentSnapshot`\<`T`\>\>

Object containing:

- `snapshot` - The Firestore QuerySnapshot
- `data` - Array of document data
- `isLoading` - Loading state
- `error` - Any error that occurred
- `retry()` - A function to retry the operation

## Example

Using with path

```typescript
const { data, loading, error } = useDoc('users/123');
```

Using with existing DocumentReference

```typescript
const docRef = doc(db, 'users/125');
const { data, loading, error } = useDoc(docRef);
```

Refetching a one-off data

```typescript
const options = { cache: RefCache.one };
const { snapshot, isLoading, retry } = useDoc('users', [where('height', '>', 160)], options);
// ...
return <button onClick={retry} disabled={isLoading}>Refresh</button>;
```

## See

- [useDocRef](../wiki/Function.useDocRef)
- [useColl](../wiki/Function.useColl)
