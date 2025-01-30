[mini-usefirebase](../wiki/globals) / useDocRef

# Function: useDocRef()

> **useDocRef**\<`T`, `R`\>(`refOrPath`: `string` \| `DocumentReference`\<`R`\>, `options`?: \{ `app`: `string` \| `FirebaseApp`; `cache`: [`RefCache`](../wiki/Enumeration.RefCache); `converter`: `FirestoreDataConverter`\<`T`\>; `db`: `Firestore`; \}): `DocumentReference`\<`T`\>

Defined in: [src/firestore/useDocRef.ts:42](https://github.com/jaycsantos/mini-usefirebase/blob/dedbc9f451563c4fc6fe894a3a9647431e731a15/src/firestore/useDocRef.ts#L42)

A custom hook for creating and memoizing Firestore DocumentReferences.

This hook can be used in two ways:

1. With an existing DocumentReference to memoize it
2. With a path string to create and memoize a new DocumentReference

## Type Parameters

| Type Parameter | Default type   | Description                                                              |
| -------------- | -------------- | ------------------------------------------------------------------------ |
| `T`            | `DocumentData` | The type of document data if converter is used, defaults to DocumentData |
| `R`            | `DocumentData` | -                                                                        |

## Parameters

| Parameter            | Type                                                                                                                                                     | Description                                                                                  |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `refOrPath`          | `string` \| `DocumentReference`\<`R`\>                                                                                                                   | String path to the document or a DocumentReference                                           |
| `options`?           | \{ `app`: `string` \| `FirebaseApp`; `cache`: [`RefCache`](../wiki/Enumeration.RefCache); `converter`: `FirestoreDataConverter`\<`T`\>; `db`: `Firestore`; \} | Hook options                                                                                 |
| `options.app`?       | `string` \| `FirebaseApp`                                                                                                                                | Firebase App instance or app name                                                            |
| `options.cache`?     | [`RefCache`](../wiki/Enumeration.RefCache)                                                                                                                    | The cache strategy to use for listening or fetching Firestore data. Defaults to "liveServer" |
| `options.converter`? | `FirestoreDataConverter`\<`T`\>                                                                                                                          | Data converter for the document reference.                                                   |
| `options.db`?        | `Firestore`                                                                                                                                              | Firestore instance                                                                           |

## Returns

`DocumentReference`\<`T`\>

A memoized DocumentReference instance. The same reference is returned
unless the path or reference changes (compared using refEqual)

## Example

```typescript
// Using with path
const docRef = useDocRef('users/123');

// Using with existing reference
const docRef = useDocRef(existingDocRef);

// Using with converter
const docRef = useDocRef<UserType>('users/123', {
  converter: userConverter,
});
```

## See

- [useDoc](../wiki/Function.useDoc)
- [useCollRef](../wiki/Function.useCollRef)
