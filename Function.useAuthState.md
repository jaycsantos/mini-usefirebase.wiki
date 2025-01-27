[mini-usefirebase](../wiki/globals) / useAuthState

# Function: useAuthState()

> **useAuthState**(`options`?: \{ `app`: `string` \| `FirebaseApp`; `auth`: `Auth`; `onChange`: (`user`: `null` \| `User`) => `void` \| `Promise`\<`void`\>; \}): `AsyncUser`

Defined in: [src/authentication/useAuthState.ts:37](https://github.com/jaycsantos/mini-usefirebase/blob/909ea4afd0624c2c72fd2a8611349ffa5b1cbf55/src/authentication/useAuthState.ts#L37)

A hook that provides the current authenticated user state.

This hook listens to Firebase authentication state changes and returns the current user,
loading state, and any authentication errors that occur.

## Parameters

| Parameter           | Type                                                                                                                             | Description                                          |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| `options`?          | \{ `app`: `string` \| `FirebaseApp`; `auth`: `Auth`; `onChange`: (`user`: `null` \| `User`) => `void` \| `Promise`\<`void`\>; \} | auth options                                         |
| `options.app`?      | `string` \| `FirebaseApp`                                                                                                        | The Firebase application instance or name of the app |
| `options.auth`?     | `Auth`                                                                                                                           | -                                                    |
| `options.onChange`? | (`user`: `null` \| `User`) => `void` \| `Promise`\<`void`\>                                                                      | callback when the auth state changes                 |

## Returns

`AsyncUser`

An object containing:

- user: The current User object or null if not authenticated
- isLoading: Boolean indicating if the authentication state is being determined
- error: Any error that occurred during authentication

## Example

```typescript
const { user, isLoading, error } = useAuthUser({
  onChange: async (user) => {
    console.log('Auth state changed:', user);
  },
});
```

## See

- [useAuthCallback](../wiki/Function.useAuthCallback)
