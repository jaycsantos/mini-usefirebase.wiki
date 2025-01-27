[mini-usefirebase](../wiki/globals) / useAuthCallback

# Function: useAuthCallback()

> **useAuthCallback**\<`R`, `A`\>(`callback`: (`auth`: `Auth`, ...`args`: `A`) => `R` \| `PromiseLike`\<`R`\>, `options`?: \{ `app`: `string` \| `FirebaseApp`; `auth`: `Auth`; `onResult`: (`result`: `undefined` \| `R`, `error`?: `unknown`) => `void`; \}): \{ `error`: `null` \| `Error`; `invoke`: (...`args`: `A`) => `void`; `isLoading`: `boolean`; `result`: `null` \| `R`; \}

Defined in: [src/authentication/useAuthCallback.ts:54](https://github.com/jaycsantos/mini-usefirebase/blob/909ea4afd0624c2c72fd2a8611349ffa5b1cbf55/src/authentication/useAuthCallback.ts#L54)

A hook that wraps Firebase Auth operations with state management and error handling.

Accepts a callback that takes the Firebase Auth instance and additional arguments.
See [firebase documentation](https://firebase.google.com/docs/reference/js/auth.md#functionauth_) for comprehensive list.

## Type Parameters

| Type Parameter            | Description                           |
| ------------------------- | ------------------------------------- |
| `R`                       | Return type of the callback           |
| `A` _extends_ `unknown`[] | Array type for the callback arguments |

## Parameters

| Parameter           | Type                                                                                                                               | Description                                                                                                         |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `callback`          | (`auth`: `Auth`, ...`args`: `A`) => `R` \| `PromiseLike`\<`R`\>                                                                    | A function that takes Firebase Auth instance and additional arguments, and can be void or return a promise or value |
| `options`?          | \{ `app`: `string` \| `FirebaseApp`; `auth`: `Auth`; `onResult`: (`result`: `undefined` \| `R`, `error`?: `unknown`) => `void`; \} | auth options                                                                                                        |
| `options.app`?      | `string` \| `FirebaseApp`                                                                                                          | The Firebase application instance or name of the app                                                                |
| `options.auth`?     | `Auth`                                                                                                                             | -                                                                                                                   |
| `options.onResult`? | (`result`: `undefined` \| `R`, `error`?: `unknown`) => `void`                                                                      | Callback when the operation completes                                                                               |

## Returns

\{ `error`: `null` \| `Error`; `invoke`: (...`args`: `A`) => `void`; `isLoading`: `boolean`; `result`: `null` \| `R`; \}

An object containing:

- invoke: Function to execute the auth operation. Calling invoke while isLoading will do nothing.
- result: The result of the last operation. Last result will be kept stale if invoke is called again.
- isLoading: Boolean indicating if an operation is in progress
- error: Any error that occurred during the operation or auth initialization

| Name                               | Type                       | Default value | Defined in                                                                                                                                                                         |
| ---------------------------------- | -------------------------- | ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <a id="error"></a> `error`         | `null` \| `Error`          | -             | [src/authentication/useAuthCallback.ts:82](https://github.com/jaycsantos/mini-usefirebase/blob/909ea4afd0624c2c72fd2a8611349ffa5b1cbf55/src/authentication/useAuthCallback.ts#L82) |
| <a id="invoke"></a> `invoke`       | (...`args`: `A`) => `void` | -             | [src/authentication/useAuthCallback.ts:79](https://github.com/jaycsantos/mini-usefirebase/blob/909ea4afd0624c2c72fd2a8611349ffa5b1cbf55/src/authentication/useAuthCallback.ts#L79) |
| <a id="isloading"></a> `isLoading` | `boolean`                  | -             | [src/authentication/useAuthCallback.ts:81](https://github.com/jaycsantos/mini-usefirebase/blob/909ea4afd0624c2c72fd2a8611349ffa5b1cbf55/src/authentication/useAuthCallback.ts#L81) |
| <a id="result"></a> `result`       | `null` \| `R`              | value         | [src/authentication/useAuthCallback.ts:80](https://github.com/jaycsantos/mini-usefirebase/blob/909ea4afd0624c2c72fd2a8611349ffa5b1cbf55/src/authentication/useAuthCallback.ts#L80) |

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
