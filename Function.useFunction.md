[mini-usefirebase](../wiki/globals) / useFunction

# Function: useFunction()

> **useFunction**\<`RequestData`, `ResponseData`, `StreamData`\>(`nameOrUrl`: `null` \| `string`, `options`?: \{ `app`: `string` \| `FirebaseApp`; `functions`: `Functions`; `limitedUseAppCheckTokens`: `boolean`; `onStream`: `null` \| (`data`: `Awaited`\<`StreamData`\>) => `void`; `regionOrCustomDomain`: `string`; `timeout`: `number`; \}): \{ `error`: `null` \| `Error`; `invoke`: (`data`?: `null` \| `RequestData`) => `void`; `isLoading`: `boolean`; `result`: `null` \| `ResponseData`; `stream`: (`data`?: `null` \| `RequestData`) => `void`; \}

Defined in: [src/functions/useFunction.ts:39](https://github.com/jaycsantos/mini-usefirebase/blob/dc048b334cbfd46c07da8b629f4017ec2795645e/src/functions/useFunction.ts#L39)

A React hook that provides an interface to call Firebase Cloud Functions.

## Type Parameters

| Type Parameter | Default type | Description                                 |
| -------------- | ------------ | ------------------------------------------- |
| `RequestData`  | `unknown`    | The type of data sent to the function       |
| `ResponseData` | `unknown`    | The type of data received from the function |
| `StreamData`   | `unknown`    | The type of data received in stream mode    |

## Parameters

| Parameter                           | Type                                                                                                                                                                                                                                 | Description                                                                                                                                                                                                                     |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `nameOrUrl`                         | `null` \| `string`                                                                                                                                                                                                                   | The name of the Cloud Function or its complete URL. If null, the operation is stopped                                                                                                                                           |
| `options`?                          | \{ `app`: `string` \| `FirebaseApp`; `functions`: `Functions`; `limitedUseAppCheckTokens`: `boolean`; `onStream`: `null` \| (`data`: `Awaited`\<`StreamData`\>) => `void`; `regionOrCustomDomain`: `string`; `timeout`: `number`; \} | Configuration options for the function call                                                                                                                                                                                     |
| `options.app`?                      | `string` \| `FirebaseApp`                                                                                                                                                                                                            | Firebase App instance or app name                                                                                                                                                                                               |
| `options.functions`?                | `Functions`                                                                                                                                                                                                                          | Cloud Functions instance                                                                                                                                                                                                        |
| `options.limitedUseAppCheckTokens`? | `boolean`                                                                                                                                                                                                                            | If set to true, uses a limited-use App Check token for callable function requests from this instance of Functions. You must use limited-use tokens to call functions with replay protection enabled. By default, this is false. |
| `options.onStream`?                 | `null` \| (`data`: `Awaited`\<`StreamData`\>) => `void`                                                                                                                                                                              | Callback when streaming a function                                                                                                                                                                                              |
| `options.regionOrCustomDomain`?     | `string`                                                                                                                                                                                                                             | **See** https://firebase.google.com/docs/reference/js/functions.md#getfunctions_60f2095                                                                                                                                         |
| `options.timeout`?                  | `number`                                                                                                                                                                                                                             | Time in milliseconds after which to cancel if there is no response. Default is 70000.                                                                                                                                           |

## Returns

\{ `error`: `null` \| `Error`; `invoke`: (`data`?: `null` \| `RequestData`) => `void`; `isLoading`: `boolean`; `result`: `null` \| `ResponseData`; `stream`: (`data`?: `null` \| `RequestData`) => `void`; \}

An object containing:

- result: The response data from the function
- isLoading: Boolean indicating if the function is currently executing
- error: Any error that occurred during execution
- invoke: Function to call the Cloud Function normally
- stream: Function to call the Cloud Function in stream mode

| Name                               | Type                                         | Defined in                                                                                                                                                       |
| ---------------------------------- | -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <a id="error"></a> `error`         | `null` \| `Error`                            | [src/functions/useFunction.ts:97](https://github.com/jaycsantos/mini-usefirebase/blob/dc048b334cbfd46c07da8b629f4017ec2795645e/src/functions/useFunction.ts#L97) |
| <a id="invoke"></a> `invoke`       | (`data`?: `null` \| `RequestData`) => `void` | [src/functions/useFunction.ts:48](https://github.com/jaycsantos/mini-usefirebase/blob/dc048b334cbfd46c07da8b629f4017ec2795645e/src/functions/useFunction.ts#L48) |
| <a id="isloading"></a> `isLoading` | `boolean`                                    | [src/functions/useFunction.ts:97](https://github.com/jaycsantos/mini-usefirebase/blob/dc048b334cbfd46c07da8b629f4017ec2795645e/src/functions/useFunction.ts#L97) |
| <a id="result"></a> `result`       | `null` \| `ResponseData`                     | [src/functions/useFunction.ts:97](https://github.com/jaycsantos/mini-usefirebase/blob/dc048b334cbfd46c07da8b629f4017ec2795645e/src/functions/useFunction.ts#L97) |
| <a id="stream"></a> `stream`       | (`data`?: `null` \| `RequestData`) => `void` | [src/functions/useFunction.ts:49](https://github.com/jaycsantos/mini-usefirebase/blob/dc048b334cbfd46c07da8b629f4017ec2795645e/src/functions/useFunction.ts#L49) |

## Example

```typescript
const { result, isLoading, error, invoke } = useFunction<RequestType, ResponseType>('functionName');
// ...

return <Button disabled={isLoading} onClick={()=>invoke({ data: 'example' })}>Call Function</Button>
```
