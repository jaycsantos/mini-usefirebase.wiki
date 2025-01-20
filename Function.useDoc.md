[mini-usefirebase](../wiki/globals) / useDoc

# Function: useDoc()

> **useDoc**\<`T`\>(`pathOrRef`: `string` \| `DocumentReference`\<`T`\>, `options`?: [`RefOptions`](../wiki/Interface.RefOptions)\<`T`\>): [`RefResult`](../wiki/Interface.RefResult)\<`T`, `DocumentSnapshot`\<`T`\>\>

Defined in: [src/firestore/useDoc.ts:58](https://github.com/jaycsantos/mini-usefirebase/blob/0b98db0544f0e73b3d5e4dc2f0eb4d5b6fd79e2c/src/firestore/useDoc.ts#L58)

Hook to fetch or subscribe to a Firestore document.

Internally uses [useDocRef](../wiki/Function.useDocRef) to memoize the DocumentReference.

## Type Parameters

| Type Parameter | Default type   | Description                                                                  |
| -------------- | -------------- | ---------------------------------------------------------------------------- |
| `T`            | `DocumentData` | The type of document data. Defaults to DocumentData if no converter is used. |

## Parameters

| Parameter   | Type                                           | Description                                        |
| ----------- | ---------------------------------------------- | -------------------------------------------------- |
| `pathOrRef` | `string` \| `DocumentReference`\<`T`\>         | String path to the document or a DocumentReference |
| `options`?  | [`RefOptions`](../wiki/Interface.RefOptions)\<`T`\> | Hook options                                       |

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
