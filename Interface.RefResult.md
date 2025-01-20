[mini-usefirebase](../wiki/globals) / RefResult

# Interface: RefResult\<T, S\>

Defined in: [src/firestore/types.ts:98](https://github.com/jaycsantos/mini-usefirebase/blob/0b98db0544f0e73b3d5e4dc2f0eb4d5b6fd79e2c/src/firestore/types.ts#L98)

Result object for Firestore operations.
FirestoreResult<T, S>

## Type Parameters

| Type Parameter | Description                    |
| -------------- | ------------------------------ |
| `T`            | The type of document data      |
| `S`            | The type of Firestore snapshot |

## Properties

| Property                           | Type              | Description                                                                          | Defined in                                                                                                                                             |
| ---------------------------------- | ----------------- | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| <a id="data"></a> `data?`          | `T`               | The document data                                                                    | [src/firestore/types.ts:100](https://github.com/jaycsantos/mini-usefirebase/blob/0b98db0544f0e73b3d5e4dc2f0eb4d5b6fd79e2c/src/firestore/types.ts#L100) |
| <a id="error"></a> `error`         | `null` \| `Error` | Any error that occurred during the operation.                                        | [src/types.ts:32](https://github.com/jaycsantos/mini-usefirebase/blob/0b98db0544f0e73b3d5e4dc2f0eb4d5b6fd79e2c/src/types.ts#L32)                       |
| <a id="isloading"></a> `isLoading` | `boolean`         | Whether the operation is currently loading.                                          | [src/types.ts:30](https://github.com/jaycsantos/mini-usefirebase/blob/0b98db0544f0e73b3d5e4dc2f0eb4d5b6fd79e2c/src/types.ts#L30)                       |
| <a id="retry"></a> `retry`         | () => `void`      | Forces the operation to retry. Clears any previous error and sets isLoading to true. | [src/types.ts:34](https://github.com/jaycsantos/mini-usefirebase/blob/0b98db0544f0e73b3d5e4dc2f0eb4d5b6fd79e2c/src/types.ts#L34)                       |
| <a id="snapshot"></a> `snapshot`   | `null` \| `S`     | The Firestore snapshot                                                               | [src/firestore/types.ts:102](https://github.com/jaycsantos/mini-usefirebase/blob/0b98db0544f0e73b3d5e4dc2f0eb4d5b6fd79e2c/src/firestore/types.ts#L102) |
