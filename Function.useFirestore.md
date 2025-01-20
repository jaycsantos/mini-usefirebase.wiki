[mini-usefirebase](../wiki/globals) / useFirestore

# Function: useFirestore()

> **useFirestore**(`options`?: `Partial`\<\{ `app`: `FirebaseApp`; \}\>): () => `Firestore`

Defined in: [src/firestore/useFirestore.ts:24](https://github.com/jaycsantos/useFirebase/blob/d03526277268cb3bd514d96d527e1fbf246e90a8/src/firestore/useFirestore.ts#L24)

React hook to initialize and access Firebase Firestore

## Parameters

| Parameter  | Type                                     | Description                               |
| ---------- | ---------------------------------------- | ----------------------------------------- |
| `options`? | `Partial`\<\{ `app`: `FirebaseApp`; \}\> | Hook options, can pass app or db instance |

## Returns

`Function`

A function that returns the [Firestore](https://firebase.google.com/docs/reference/js/firebase.firestore) database

### Returns

`Firestore`

## Example

```tsx
const getDb = useFirestore();
const db = getDb();
```

## Remarks

- useFirebase hook is used if options is not provided
