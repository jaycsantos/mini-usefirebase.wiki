[mini-usefirebase](../wiki/globals) / useAuthUserCallback

# Function: useAuthUserCallback()

> **useAuthUserCallback**\<`R`, `A`\>(`callback`: (`user`: `User`, ...`args`: `A`) => `R` \| `PromiseLike`\<`R`\>, `options`?: \{ `app`: `string` \| `FirebaseApp`; `auth`: `Auth`; `onResult`: (`result`: `undefined` \| `R`, `error`?: `unknown`) => `void`; \}): \{ `error`: `null` \| `Error`; `invoke`: (...`args`: `A`) => `void`; `isLoading`: `boolean`; `result`: `null` \| `R`; \}

Defined in: [src/authentication/useAuthUserCallback.ts:56](https://github.com/jaycsantos/mini-usefirebase/blob/e657a8958573346755610c31b967617639e39457/src/authentication/useAuthUserCallback.ts#L56)

A hook that wraps Firebase Auth User operations with state management and error handling.

Accepts a callback that takes the Firebase Auth User instance and additional arguments.
See [firebase documentation](https://firebase.google.com/docs/reference/js/auth#functionuser_) for comprehensive list.

## Type Parameters

| Type Parameter            | Description                           |
| ------------------------- | ------------------------------------- |
| `R`                       | Return type of the callback           |
| `A` _extends_ `unknown`[] | Array type for the callback arguments |

## Parameters

| Parameter           | Type                                                                                                                               | Description                                                                                                |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `callback`          | (`user`: `User`, ...`args`: `A`) => `R` \| `PromiseLike`\<`R`\>                                                                    | A function that takes Firebase Auth User instance and additional arguments, and returns a promise or value |
| `options`?          | \{ `app`: `string` \| `FirebaseApp`; `auth`: `Auth`; `onResult`: (`result`: `undefined` \| `R`, `error`?: `unknown`) => `void`; \} |                                                                                                            |
| `options.app`?      | `string` \| `FirebaseApp`                                                                                                          | Firebase App instance or app name                                                                          |
| `options.auth`?     | `Auth`                                                                                                                             | Auth instance                                                                                              |
| `options.onResult`? | (`result`: `undefined` \| `R`, `error`?: `unknown`) => `void`                                                                      | Callback when the operation completes                                                                      |

## Returns

\{ `error`: `null` \| `Error`; `invoke`: (...`args`: `A`) => `void`; `isLoading`: `boolean`; `result`: `null` \| `R`; \}

An object containing:

- invoke: Function to execute the auth operation
- result: The result of the last operation
- isLoading: Boolean indicating if an operation is in progress
- error: Any error that occurred during the operation or auth initialization

| Name                               | Type                       | Default value | Defined in                                                                                                                                                                                 |
| ---------------------------------- | -------------------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| <a id="error"></a> `error`         | `null` \| `Error`          | -             | [src/authentication/useAuthUserCallback.ts:87](https://github.com/jaycsantos/mini-usefirebase/blob/e657a8958573346755610c31b967617639e39457/src/authentication/useAuthUserCallback.ts#L87) |
| <a id="invoke"></a> `invoke`       | (...`args`: `A`) => `void` | -             | [src/authentication/useAuthUserCallback.ts:84](https://github.com/jaycsantos/mini-usefirebase/blob/e657a8958573346755610c31b967617639e39457/src/authentication/useAuthUserCallback.ts#L84) |
| <a id="isloading"></a> `isLoading` | `boolean`                  | -             | [src/authentication/useAuthUserCallback.ts:86](https://github.com/jaycsantos/mini-usefirebase/blob/e657a8958573346755610c31b967617639e39457/src/authentication/useAuthUserCallback.ts#L86) |
| <a id="result"></a> `result`       | `null` \| `R`              | value         | [src/authentication/useAuthUserCallback.ts:85](https://github.com/jaycsantos/mini-usefirebase/blob/e657a8958573346755610c31b967617639e39457/src/authentication/useAuthUserCallback.ts#L85) |

## Example

```typescript
const { invoke, result, isLoading, error } = useAuthUserCallback(updatePassword);
//...
return <Button onClick={() => invoke(newPassword)} disabled={isLoading}>Submit</Button>;
```

or pass a custom callback

```typescript
const { invoke, result, isLoading, error } = useAuthUserCallback(async(user, email, password)=>{
  await updateEmail(user, email);
  await updatePassword(user, password);
  return true;
});
//...
return <Button onClick={() => invoke(email, password)} disabled={isLoading}>Submit</Button>;
```

## See

- [useAuthState](../wiki/Function.useAuthState)
- [useAuthCallback](../wiki/Function.useAuthCallback)
