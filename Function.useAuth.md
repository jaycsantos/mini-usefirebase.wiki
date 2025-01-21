[mini-usefirebase](../wiki/globals) / useAuth

# Function: useAuth()

> **useAuth**(`options`?: \{ `app`: `FirebaseApp`; \}): () => `Auth`

Defined in: src/authentication/useAuth.ts:32

A hook that provides access to Firebase Authentication.

## Parameters

| Parameter      | Type                        | Description                                                            |
| -------------- | --------------------------- | ---------------------------------------------------------------------- |
| `options`?     | \{ `app`: `FirebaseApp`; \} | Optional configuration object that can include a Firebase App instance |
| `options.app`? | `FirebaseApp`               | The Firebase application instance                                      |

## Returns

`Function`

A function that returns the Firebase Auth instance

### Returns

`Auth`

## Example

```typescript
const getAuth = useAuth();
const auth = getAuth();
```

With custom Firebase app

```typescript
const customApp = initializeApp({ ... });
const getAuth = useAuth({ app: customApp });
const auth = getAuth();
```

## See

- [useAuthCallback](../wiki/Function.useAuthCallback)
- [useAuthUserCallback](../wiki/Function.useAuthUserCallback)
