[mini-usefirebase](../wiki/globals) / useCollRef

# Function: useCollRef()

> **useCollRef**\<`T`\>(`refOrName`: `string` \| `Query`, `constraints`?: `QueryConstraint` \| `QueryConstraint`[], `options`?: [`RefOptions`](../wiki/Interface.RefOptions)\<`T`\>): `Query`\<`T`\>

Defined in: [src/firestore/useCollRef.ts:45](https://github.com/jaycsantos/mini-usefirebase/blob/0b98db0544f0e73b3d5e4dc2f0eb4d5b6fd79e2c/src/firestore/useCollRef.ts#L45)

A React hook that creates and memoizes a Firestore collection reference with query constraints.

## Type Parameters

| Type Parameter | Default type   | Description                                                                      |
| -------------- | -------------- | -------------------------------------------------------------------------------- |
| `T`            | `DocumentData` | The type of document data. Defaults to DocumentData if no converter is provided. |

## Parameters

| Parameter      | Type                                           | Description                                 |
| -------------- | ---------------------------------------------- | ------------------------------------------- |
| `refOrName`    | `string` \| `Query`                            | Collection path string or a Firestore Query |
| `constraints`? | `QueryConstraint` \| `QueryConstraint`[]       | Single or an array of query constraints     |
| `options`?     | [`RefOptions`](../wiki/Interface.RefOptions)\<`T`\> | Hook options                                |

## Returns

`Query`\<`T`\>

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
