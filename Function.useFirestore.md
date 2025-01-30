[mini-usefirebase](../wiki/globals) / useFirestore

# Function: useFirestore()

> **useFirestore**(`options`?: \{ `app`: `string` \| `FirebaseApp`; `db`: `Firestore`; \}): `Firestore`

Defined in: [src/firestore/useFirestore.ts:24](https://github.com/jaycsantos/mini-usefirebase/blob/dedbc9f451563c4fc6fe894a3a9647431e731a15/src/firestore/useFirestore.ts#L24)

React hook to initialize and access Firebase Firestore

## Parameters

| Parameter      | Type                                                       | Description                       |
| -------------- | ---------------------------------------------------------- | --------------------------------- |
| `options`?     | \{ `app`: `string` \| `FirebaseApp`; `db`: `Firestore`; \} | Optional configuration object     |
| `options.app`? | `string` \| `FirebaseApp`                                  | Firebase App instance or app name |
| `options.db`?  | `Firestore`                                                | Firestore instance                |

## Returns

`Firestore`

The [Firestore](https://firebase.google.com/docs/reference/js/firebase.firestore) database instance

## Example

```tsx
const getDb = useFirestore();
const db = getDb();
```

## Remarks

uses useFirebase hook to resolve the firebase app instance
