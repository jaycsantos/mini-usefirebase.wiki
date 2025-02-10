[mini-usefirebase](../wiki/globals) / useSnapshot

# Function: useSnapshot()

> **useSnapshot**\<`T`\>(`snapshot`: `null` \| `T`): `T` \| `null`

Defined in: [src/firestore/useSnapshot.ts:50](https://github.com/jaycsantos/mini-usefirebase/blob/dc048b334cbfd46c07da8b629f4017ec2795645e/src/firestore/useSnapshot.ts#L50)

Utility hook that compares Firestore document snapshots using the `snapshotEqual` function.
This hook helps prevent unnecessary re-renders when working with Firestore snapshots.

## Type Parameters

| Type Parameter                                              | Description                               |
| ----------------------------------------------------------- | ----------------------------------------- |
| `T` _extends_ `QueryDocumentSnapshot` \| `DocumentSnapshot` | DocumentSnapshot or QueryDocumentSnapshot |

## Parameters

| Parameter  | Type          | Description                                |
| ---------- | ------------- | ------------------------------------------ |
| `snapshot` | `null` \| `T` | The Firestore document snapshot to compare |

## Returns

`T` \| `null`

A memoized version of the snapshot that only changes when the snapshot content changes

## Remarks

If you are using [useDoc](../wiki/Function.useDoc) hook, the snapshots are already memoized. However [useColl](../wiki/Function.useColl)
returns a QuerySnapshot which is a list of QueryDocumentSnapshot which is not memoized. And each
QueryDocumentSnapshot can only be efficiently memoized by something like `useSnapshot` when iterated.

## Examples

```typescript
const memoizedSnapshot = useSnapshot(documentSnapshot);
```

A sample resuable component that memo-wraps the snapshot component. This makes it so that even if the
query result is updated, the component will only re-render if the snapshot content changes.

```typescript
import { DocumentSnapshot, QueryDocumentSnapshot } from 'firebase/firestore';
import { useSnapshot } from 'mini-usefirebase';
import { JSX, useMemo } from 'react';

export default function MemoSnapshot<T extends DocumentSnapshot | QueryDocumentSnapshot>({
  snapshot,
  render,
}: {
  snapshot: T;
  render: (snapshot: T) => JSX.Element;
}) {
  const msnap = useSnapshot(snapshot);
  return useMemo(() => render(msnap), [msnap]);
}
```

to use

```typescript
{querySnapshot.docs.map((snap) => (
  <MemoSnapshot key={snap.id} snapshot={snap} render={(memoSnap) => (
    <ItemComponent snapshot={memoSnap} />
  )} />
))}
```

ItemComponent only re-renders when the snapshot content changes even if querySnapshot changes.
