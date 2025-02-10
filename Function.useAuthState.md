[mini-usefirebase](../wiki/globals) / useAuthState

# Function: useAuthState()

> **useAuthState**(`options`?: \{ `app`: `string` \| `FirebaseApp`; `auth`: `Auth`; `onChange`: (`user`: `null` \| `User`) => `void` \| `Promise`\<`void`\>; \}): `AsyncUser`

Defined in: [src/authentication/useAuthState.ts:39](https://github.com/jaycsantos/mini-usefirebase/blob/dc048b334cbfd46c07da8b629f4017ec2795645e/src/authentication/useAuthState.ts#L39)

A hook that provides the current authenticated user state.

This hook listens to Firebase authentication state changes and returns the current user,
loading state, and any authentication errors that occur.

## Parameters

| Parameter           | Type                                                                                                                             | Description                          |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ |
| `options`?          | \{ `app`: `string` \| `FirebaseApp`; `auth`: `Auth`; `onChange`: (`user`: `null` \| `User`) => `void` \| `Promise`\<`void`\>; \} |                                      |
| `options.app`?      | `string` \| `FirebaseApp`                                                                                                        | Firebase App instance or app name    |
| `options.auth`?     | `Auth`                                                                                                                           | Auth instance                        |
| `options.onChange`? | (`user`: `null` \| `User`) => `void` \| `Promise`\<`void`\>                                                                      | callback when the auth state changes |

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
