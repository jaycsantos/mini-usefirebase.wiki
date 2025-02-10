[mini-usefirebase](../wiki/globals) / RefResult

# Interface: RefResult\<T, S\>

Defined in: [src/firestore/types.ts:113](https://github.com/jaycsantos/mini-usefirebase/blob/e657a8958573346755610c31b967617639e39457/src/firestore/types.ts#L113)

Result object for Firestore operations.
FirestoreResult<T, S>

## Type Parameters

| Type Parameter | Description                    |
| -------------- | ------------------------------ |
| `T`            | The type of document data      |
| `S`            | The type of Firestore snapshot |

## Properties

| Property                           | Modifier   | Type              | Description                                                                          | Defined in                                                                                                                                             |
| ---------------------------------- | ---------- | ----------------- | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| <a id="data"></a> `data?`          | `readonly` | `T`               | The document data                                                                    | [src/firestore/types.ts:117](https://github.com/jaycsantos/mini-usefirebase/blob/e657a8958573346755610c31b967617639e39457/src/firestore/types.ts#L117) |
| <a id="error"></a> `error`         | `readonly` | `null` \| `Error` | Any error that occurred during the operation.                                        | [src/common/types.ts:32](https://github.com/jaycsantos/mini-usefirebase/blob/e657a8958573346755610c31b967617639e39457/src/common/types.ts#L32)         |
| <a id="isloading"></a> `isLoading` | `readonly` | `boolean`         | Whether the operation is currently loading.                                          | [src/common/types.ts:30](https://github.com/jaycsantos/mini-usefirebase/blob/e657a8958573346755610c31b967617639e39457/src/common/types.ts#L30)         |
| <a id="retry"></a> `retry`         | `readonly` | () => `void`      | Forces the operation to retry. Clears any previous error and sets isLoading to true. | [src/common/types.ts:45](https://github.com/jaycsantos/mini-usefirebase/blob/e657a8958573346755610c31b967617639e39457/src/common/types.ts#L45)         |
| <a id="snapshot"></a> `snapshot`   | `readonly` | `null` \| `S`     | The Firestore snapshot                                                               | [src/firestore/types.ts:119](https://github.com/jaycsantos/mini-usefirebase/blob/e657a8958573346755610c31b967617639e39457/src/firestore/types.ts#L119) |
