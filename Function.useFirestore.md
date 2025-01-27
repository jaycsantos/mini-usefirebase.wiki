[mini-usefirebase](../wiki/globals) / useFirestore

# Function: useFirestore()

> **useFirestore**(`options`?: \{ `app`: `string` \| `FirebaseApp`; \}): `Firestore`

Defined in: [src/firestore/useFirestore.ts:24](https://github.com/jaycsantos/mini-usefirebase/blob/909ea4afd0624c2c72fd2a8611349ffa5b1cbf55/src/firestore/useFirestore.ts#L24)

React hook to initialize and access Firebase Firestore

## Parameters

| Parameter      | Type                                    | Description                                          |
| -------------- | --------------------------------------- | ---------------------------------------------------- |
| `options`?     | \{ `app`: `string` \| `FirebaseApp`; \} | Optional configuration object                        |
| `options.app`? | `string` \| `FirebaseApp`               | The Firebase application instance or name of the app |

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
