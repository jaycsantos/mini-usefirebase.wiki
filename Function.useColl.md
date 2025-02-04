[mini-usefirebase](../wiki/globals) / useColl

# Function: useColl()

> **useColl**\<`T`, `R`\>(`pathOrQuery`: `null` \| `string` \| `Query`\<`R`\>, `constraints`?: `QueryConstraint` \| `QueryConstraint`[], `options`?: \{ `app`: `string` \| `FirebaseApp`; `cache`: [`RefCache`](../wiki/Enumeration.RefCache); `converter`: `FirestoreDataConverter`\<`T`\>; `firestore`: `Firestore`; \}): [`RefResult`](../wiki/Interface.RefResult)\<`T`[], `QuerySnapshot`\<`T`\>\>

Defined in: [src/firestore/useColl.ts:87](https://github.com/jaycsantos/mini-usefirebase/blob/2190991fc3eeedf92144a36f0e9a15ad3a55c5a2/src/firestore/useColl.ts#L87)

Hook to fetch or subscribe to a Firestore collection or Query.

Internally uses [useCollRef](../wiki/Function.useCollRef) to memoize the Query reference.

## Type Parameters

| Type Parameter | Default type   | Description                                    |
| -------------- | -------------- | ---------------------------------------------- |
| `T`            | `DocumentData` | The type of document data if converter is used |
| `R`            | `DocumentData` | -                                              |

## Parameters

| Parameter            | Type                                                                                                                                                            | Description                                                                                  |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `pathOrQuery`        | `null` \| `string` \| `Query`\<`R`\>                                                                                                                            | Collection path string or a Firestore Query                                                  |
| `constraints`?       | `QueryConstraint` \| `QueryConstraint`[]                                                                                                                        | Single or an array of query constraints                                                      |
| `options`?           | \{ `app`: `string` \| `FirebaseApp`; `cache`: [`RefCache`](../wiki/Enumeration.RefCache); `converter`: `FirestoreDataConverter`\<`T`\>; `firestore`: `Firestore`; \} | Hook options                                                                                 |
| `options.app`?       | `string` \| `FirebaseApp`                                                                                                                                       | Firebase App instance or app name                                                            |
| `options.cache`?     | [`RefCache`](../wiki/Enumeration.RefCache)                                                                                                                           | The cache strategy to use for listening or fetching Firestore data. Defaults to "liveServer" |
| `options.converter`? | `FirestoreDataConverter`\<`T`\>                                                                                                                                 | Data converter for the document reference.                                                   |
| `options.firestore`? | `Firestore`                                                                                                                                                     | Firestore instance                                                                           |

## Returns

[`RefResult`](../wiki/Interface.RefResult)\<`T`[], `QuerySnapshot`\<`T`\>\>

Object containing:

- `snapshot` - Memoized firestore QuerySnapshot. But each QueryDocumentSnapshot is not memoized.
- `data` - Array of document data
- `isLoading` - Loading state
- `error` - Any error that occurred
- `retry()` - A function to retry the operation

## Example

Basic usage with collection name, gets all documents from collection

```typescript
const { data, isLoading } = useColl('users');
```

With query constraints

```typescript
const { data, isLoading } = useColl('users', [where('age', '>', 18)]);
```

With options

```typescript
const options = { cache: RefCache.oneCacheAndServer };
const { data, isLoading } = useColl('users', [where('height', '>', 160)], options);
```

With separate memoized query object

```typescript
const queryRef = useCollRef('users');
const { data, isLoading } = useColl(queryRef, [where('age', '>', 18)]);
```

Refetching will use old stale data while loading. You can use isLoading to determine
if a new data is potentially incoming.

```typescript
function MyComponent({firebaseApp}) {
  const options = { cache: RefCache.one };
  const { snapshot, isLoading, retry } = useColl('users', [where('height', '>', 160)], options);
  // ...
  return <button onClick={retry} disabled={isLoading}>Refresh</button>;
}
```

If you did not use [FirebaseAppContext](../wiki/Function.FirebaseAppContext) you need to pass the Firebase app instance or
a Firestore instance in the options.

```typescript
function MyComponent({ firebaseApp }) {
  const options = {
    app: firebaseApp, // either app
    firestore: getFirestore(firebaseApp), // or firestore
  };
  const result = useColl('users', [where('verified', '==', true)], options);
  //...
}
```

## See

- [useCollRef](../wiki/Function.useCollRef)
- [useDoc](../wiki/Function.useDoc)
