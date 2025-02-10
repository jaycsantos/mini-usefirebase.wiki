[mini-usefirebase](../wiki/globals) / useFunctions

# Function: useFunctions()

> **useFunctions**(`options`?: \{ `app`: `string` \| `FirebaseApp`; `functions`: `Functions`; `regionOrCustomDomain`: `string`; \}): `Functions`

Defined in: [src/functions/useFunctions.ts:27](https://github.com/jaycsantos/mini-usefirebase/blob/dc048b334cbfd46c07da8b629f4017ec2795645e/src/functions/useFunctions.ts#L27)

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

With a custom region

```typescript
const functions = useFunctions({ regionOrCustomDomain: 'us-central1' });
```
