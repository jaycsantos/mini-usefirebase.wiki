[mini-usefirebase](../wiki/globals) / useFunctions

# Function: useFunctions()

> **useFunctions**(`options`?: \{ `app`: `string` \| `FirebaseApp`; `functions`: `Functions`; `regionOrCustomDomain`: `string`; \}): `Functions`

Defined in: [src/functions/useFunctions.ts:27](https://github.com/jaycsantos/mini-usefirebase/blob/e657a8958573346755610c31b967617639e39457/src/functions/useFunctions.ts#L27)

Hook to get Firebase Functions instance

## Parameters

| Parameter                       | Type                                                                                                | Description                                                                             |
| ------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `options`?                      | \{ `app`: `string` \| `FirebaseApp`; `functions`: `Functions`; `regionOrCustomDomain`: `string`; \} | Optional configuration for Firebase Functions                                           |
| `options.app`?                  | `string` \| `FirebaseApp`                                                                           | Firebase App instance or app name                                                       |
| `options.functions`?            | `Functions`                                                                                         | Cloud Functions instance                                                                |
| `options.regionOrCustomDomain`? | `string`                                                                                            | **See** https://firebase.google.com/docs/reference/js/functions.md#getfunctions_60f2095 |

## Returns

`Functions`

Firebase Functions instance

## Example

```typescript
const functions = useFunctions();
```

With a custom database URL

```typescript
const functions = useFunctions({ regionOrCustomDomain: 'us-central1' });
```
