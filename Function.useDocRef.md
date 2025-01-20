[mini-usefirebase](../wiki/globals) / useDocRef

# Function: useDocRef()

> **useDocRef**\<`T`\>(`pathOrRef`: `string` \| `DocumentReference`\<`T`\>, `options`?: [`RefOptions`](../wiki/Interface.RefOptions)\<`T`\>): `DocumentReference`\<`T`\>

Defined in: [src/firestore/useDocRef.ts:42](https://github.com/jaycsantos/mini-usefirebase/blob/0b98db0544f0e73b3d5e4dc2f0eb4d5b6fd79e2c/src/firestore/useDocRef.ts#L42)

A custom hook for creating and memoizing Firestore DocumentReferences.

This hook can be used in two ways:

1. With an existing DocumentReference to memoize it
2. With a path string to create and memoize a new DocumentReference

## Type Parameters

| Type Parameter | Default type   | Description                                                              |
| -------------- | -------------- | ------------------------------------------------------------------------ |
| `T`            | `DocumentData` | The type of document data if converter is used, defaults to DocumentData |

## Parameters

| Parameter   | Type                                           | Description                                        |
| ----------- | ---------------------------------------------- | -------------------------------------------------- |
| `pathOrRef` | `string` \| `DocumentReference`\<`T`\>         | String path to the document or a DocumentReference |
| `options`?  | [`RefOptions`](../wiki/Interface.RefOptions)\<`T`\> | Hook options                                       |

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
