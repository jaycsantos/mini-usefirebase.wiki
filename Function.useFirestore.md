[mini-usefirebase](../wiki/globals) / useFirestore

# Function: useFirestore()

> **useFirestore**(`options`?: \{ `app`: `string` \| `FirebaseApp`; `firestore`: `Firestore`; \}): `Firestore`

Defined in: [src/firestore/useFirestore.ts:24](https://github.com/jaycsantos/mini-usefirebase/blob/55c0d106250c824a0939982e5f2868901760a80f/src/firestore/useFirestore.ts#L24)

React hook to initialize and access Firebase Firestore

## Parameters

| Parameter            | Type                                                              | Description                       |
| -------------------- | ----------------------------------------------------------------- | --------------------------------- |
| `options`?           | \{ `app`: `string` \| `FirebaseApp`; `firestore`: `Firestore`; \} |                                   |
| `options.app`?       | `string` \| `FirebaseApp`                                         | Firebase App instance or app name |
| `options.firestore`? | `Firestore`                                                       | Firestore instance                |

## Returns

`Firestore`

The [Firestore](https://firebase.google.com/docs/reference/js/firebase.firestore) database instance

## Example

```tsx
const firestore = useFirestore();
```

## Remarks

uses useFirebase hook to resolve the firebase app instance
