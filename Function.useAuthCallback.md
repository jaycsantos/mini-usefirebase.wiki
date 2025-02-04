[mini-usefirebase](../wiki/globals) / useAuthCallback

# Function: useAuthCallback()

> **useAuthCallback**\<`R`, `A`\>(`callback`: (`auth`: `Auth`, ...`args`: `A`) => `R` \| `PromiseLike`\<`R`\>, `options`?: \{ `app`: `string` \| `FirebaseApp`; `auth`: `Auth`; `onResult`: (`result`: `undefined` \| `R`, `error`?: `unknown`) => `void`; \}): \{ `error`: `null` \| `Error`; `invoke`: (...`args`: `A`) => `void`; `isLoading`: `boolean`; `result`: `null` \| `R`; \}

Defined in: [src/authentication/useAuthCallback.ts:56](https://github.com/jaycsantos/mini-usefirebase/blob/2190991fc3eeedf92144a36f0e9a15ad3a55c5a2/src/authentication/useAuthCallback.ts#L56)

A hook that wraps Firebase Auth operations with state management and error handling.

Accepts a callback that takes the Firebase Auth instance and additional arguments.
See [firebase documentation](https://firebase.google.com/docs/reference/js/auth.md#functionauth_) for comprehensive list.

## Type Parameters

| Type Parameter            | Description                           |
| ------------------------- | ------------------------------------- |
| `R`                       | Return type of the callback           |
| `A` _extends_ `unknown`[] | Array type for the callback arguments |

## Parameters

| Parameter           | Type                                                                                                                               | Description                                                                                                    |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `callback`          | (`auth`: `Auth`, ...`args`: `A`) => `R` \| `PromiseLike`\<`R`\>                                                                    | A function that takes Firebase Auth instance and additional arguments, and can return a promise, value or void |
| `options`?          | \{ `app`: `string` \| `FirebaseApp`; `auth`: `Auth`; `onResult`: (`result`: `undefined` \| `R`, `error`?: `unknown`) => `void`; \} |                                                                                                                |
| `options.app`?      | `string` \| `FirebaseApp`                                                                                                          | Firebase App instance or app name                                                                              |
| `options.auth`?     | `Auth`                                                                                                                             | Auth instance                                                                                                  |
| `options.onResult`? | (`result`: `undefined` \| `R`, `error`?: `unknown`) => `void`                                                                      | Callback when the operation completes                                                                          |

## Returns

\{ `error`: `null` \| `Error`; `invoke`: (...`args`: `A`) => `void`; `isLoading`: `boolean`; `result`: `null` \| `R`; \}

An object containing:

- invoke: Function to execute the auth operation. Calling invoke while isLoading will do nothing.
- result: The result of the last operation. Last result will be kept stale if invoke is called again.
- isLoading: Boolean indicating if an operation is in progress
- error: Any error that occurred during the operation or auth initialization

| Name                               | Type                       | Default value | Defined in                                                                                                                                                                         |
| ---------------------------------- | -------------------------- | ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <a id="error"></a> `error`         | `null` \| `Error`          | -             | [src/authentication/useAuthCallback.ts:88](https://github.com/jaycsantos/mini-usefirebase/blob/2190991fc3eeedf92144a36f0e9a15ad3a55c5a2/src/authentication/useAuthCallback.ts#L88) |
| <a id="invoke"></a> `invoke`       | (...`args`: `A`) => `void` | -             | [src/authentication/useAuthCallback.ts:85](https://github.com/jaycsantos/mini-usefirebase/blob/2190991fc3eeedf92144a36f0e9a15ad3a55c5a2/src/authentication/useAuthCallback.ts#L85) |
| <a id="isloading"></a> `isLoading` | `boolean`                  | -             | [src/authentication/useAuthCallback.ts:87](https://github.com/jaycsantos/mini-usefirebase/blob/2190991fc3eeedf92144a36f0e9a15ad3a55c5a2/src/authentication/useAuthCallback.ts#L87) |
| <a id="result"></a> `result`       | `null` \| `R`              | value         | [src/authentication/useAuthCallback.ts:86](https://github.com/jaycsantos/mini-usefirebase/blob/2190991fc3eeedf92144a36f0e9a15ad3a55c5a2/src/authentication/useAuthCallback.ts#L86) |

## Example

```typescript
const { invoke, result, isLoading, error } = useAuthCallback(sendSignInLinkToEmail);
//...
return <Button onClick={() => invoke(email)} disabled={isLoading} >Send To Email</Button>;
```

or pass a custom callback

```typescript
const { invoke, result, isLoading, error } = useAuthCallback(async (auth, email, password) => {
  const userCred = await createUserWithEmailAndPassword(auth, email, password);
  await sendEmailVerification(userCred.user);
  return userCred.user;
});
//...
return <Button onClick={() => invoke(email, password)} disabled={isLoading} >Submit</Button>;
```

## See

- [useAuthState](../wiki/Function.useAuthState)
- [useAuthUserCallback](../wiki/Function.useAuthUserCallback)
