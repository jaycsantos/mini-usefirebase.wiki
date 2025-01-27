[mini-usefirebase](../wiki/globals) / useAuth

# Function: useAuth()

> **useAuth**(`options`?: \{ `app`: `string` \| `FirebaseApp`; \}): `Auth`

Defined in: [src/authentication/useAuth.ts:35](https://github.com/jaycsantos/mini-usefirebase/blob/56242b40058a5f59fdd04c9e077dd6d913734627/src/authentication/useAuth.ts#L35)

A hook that provides access to Firebase Authentication.

## Parameters

| Parameter      | Type                                    | Description                                                            |
| -------------- | --------------------------------------- | ---------------------------------------------------------------------- |
| `options`?     | \{ `app`: `string` \| `FirebaseApp`; \} | Optional configuration object that can include a Firebase App instance |
| `options.app`? | `string` \| `FirebaseApp`               | The Firebase application instance or name of the app                   |

## Returns

`Auth`

A function that returns the Firebase Auth instance

## Example

```typescript
const auth = useAuth();
console.log(auth.currentUser);
```

With custom Firebase app

```typescript
const app = initializeApp({ ... });
const auth = useAuth({ app });
console.log(auth.currentUser);
```

## Remarks

uses useFirebase hook to resolve the firebase app instance

## See

- [useAuthCallback](../wiki/Function.useAuthCallback)
- [useAuthUserCallback](../wiki/Function.useAuthUserCallback)
