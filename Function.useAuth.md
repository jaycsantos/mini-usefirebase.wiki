[mini-usefirebase](../wiki/globals) / useAuth

# Function: useAuth()

> **useAuth**(`options`?: \{ `app`: `string` \| `FirebaseApp`; `auth`: `Auth`; \}): `Auth`

Defined in: [src/authentication/useAuth.ts:35](https://github.com/jaycsantos/mini-usefirebase/blob/129e56362f86bf1bb626b32535cff1709d99955f/src/authentication/useAuth.ts#L35)

A hook that provides access to Firebase Authentication.

## Parameters

| Parameter       | Type                                                    | Description                       |
| --------------- | ------------------------------------------------------- | --------------------------------- |
| `options`?      | \{ `app`: `string` \| `FirebaseApp`; `auth`: `Auth`; \} |                                   |
| `options.app`?  | `string` \| `FirebaseApp`                               | Firebase App instance or app name |
| `options.auth`? | `Auth`                                                  | Auth instance                     |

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
