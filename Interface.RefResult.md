[mini-usefirebase](../wiki/globals) / RefResult

# Interface: RefResult\<T, S\>

Defined in: [src/firestore/types.ts:113](https://github.com/jaycsantos/mini-usefirebase/blob/2190991fc3eeedf92144a36f0e9a15ad3a55c5a2/src/firestore/types.ts#L113)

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
| <a id="data"></a> `data?`          | `T`               | The document data                                                                    | [src/firestore/types.ts:116](https://github.com/jaycsantos/mini-usefirebase/blob/2190991fc3eeedf92144a36f0e9a15ad3a55c5a2/src/firestore/types.ts#L116) |
| <a id="error"></a> `error`         | `null` \| `Error` | Any error that occurred during the operation.                                        | [src/common/types.ts:32](https://github.com/jaycsantos/mini-usefirebase/blob/2190991fc3eeedf92144a36f0e9a15ad3a55c5a2/src/common/types.ts#L32)         |
| <a id="isloading"></a> `isLoading` | `boolean`         | Whether the operation is currently loading.                                          | [src/common/types.ts:30](https://github.com/jaycsantos/mini-usefirebase/blob/2190991fc3eeedf92144a36f0e9a15ad3a55c5a2/src/common/types.ts#L30)         |
| <a id="retry"></a> `retry`         | () => `void`      | Forces the operation to retry. Clears any previous error and sets isLoading to true. | [src/common/types.ts:45](https://github.com/jaycsantos/mini-usefirebase/blob/2190991fc3eeedf92144a36f0e9a15ad3a55c5a2/src/common/types.ts#L45)         |
| <a id="snapshot"></a> `snapshot`   | `null` \| `S`     | The Firestore snapshot                                                               | [src/firestore/types.ts:118](https://github.com/jaycsantos/mini-usefirebase/blob/2190991fc3eeedf92144a36f0e9a15ad3a55c5a2/src/firestore/types.ts#L118) |
