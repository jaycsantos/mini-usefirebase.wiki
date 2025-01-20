[mini-usefirebase](../wiki/globals) / useAggr

# Function: useAggr()

> **useAggr**\<`T`\>(`query`: `Query`, `aggregate`: `T`): [`RefResult`](../wiki/Interface.RefResult)\<`AggregateSpecData`\<`T`\>, `AggregateQuerySnapshot`\<`T`\>\>

Defined in: [src/firestore/useAggr.ts:47](https://github.com/jaycsantos/mini-usefirebase/blob/0b98db0544f0e73b3d5e4dc2f0eb4d5b6fd79e2c/src/firestore/useAggr.ts#L47)

Hook to retrieve aggregate data from a Firestore query.

## Type Parameters

| Type Parameter                | Description                                        |
| ----------------------------- | -------------------------------------------------- |
| `T` _extends_ `AggregateSpec` | The type of AggregateSpec being used for the query |

## Parameters

| Parameter   | Type    | Description                                               |
| ----------- | ------- | --------------------------------------------------------- |
| `query`     | `Query` | The Firestore query to aggregate data from                |
| `aggregate` | `T`     | The aggregate specification defining what data to collect |

## Returns

[`RefResult`](../wiki/Interface.RefResult)\<`AggregateSpecData`\<`T`\>, `AggregateQuerySnapshot`\<`T`\>\>

An object containing:

- `snapshot`: The [AggregateQuerySnapshot](https://firebase.google.com/docs/reference/js/firestore_.aggregatequerysnapshot)
- `data`: The processed aggregate data
- `isLoading`: Boolean indicating if the query is in progress
- `error`: Any error that occurred during the query
- `retry`: Function to retry the failed query

## Example

```typescript
function MyComponent(){
  const query = useCollRef('users', where('age', '>=', 30));
  const { data, isLoading } = useAggr(query, { count: count() });

  return <>{isLoading ? '...' : data.count}</>;
}
```

## See

- [useCollRef](../wiki/Function.useCollRef)
- [useColl](../wiki/Function.useColl)
