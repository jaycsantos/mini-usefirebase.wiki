[mini-usefirebase](../wiki/globals) / useFirestore

# Function: useFirestore()

> **useFirestore**(`options`?: \{ `app`: `FirebaseApp`; \}): () => `Firestore`

Defined in: [src/firestore/useFirestore.ts:24](https://github.com/jaycsantos/mini-usefirebase/blob/909ea4afd0624c2c72fd2a8611349ffa5b1cbf55/src/firestore/useFirestore.ts#L24)

React hook to initialize and access Firebase Firestore

## Parameters

| Parameter      | Type                        | Description                               |
| -------------- | --------------------------- | ----------------------------------------- |
| `options`?     | \{ `app`: `FirebaseApp`; \} | Hook options, can pass app or db instance |
| `options.app`? | `FirebaseApp`               | The Firebase application instance         |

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
