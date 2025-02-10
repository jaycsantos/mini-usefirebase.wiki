[mini-usefirebase](../wiki/globals) / useFirestore

# Function: useFirestore()

> **useFirestore**(`options`?: \{ `app`: `string` \| `FirebaseApp`; `firestore`: `Firestore`; \}): `Firestore`

Defined in: [src/firestore/useFirestore.ts:24](https://github.com/jaycsantos/mini-usefirebase/blob/e657a8958573346755610c31b967617639e39457/src/firestore/useFirestore.ts#L24)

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
