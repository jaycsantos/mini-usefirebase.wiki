[mini-usefirebase](../wiki/globals) / RefResult

# Interface: RefResult\<T, S\>

Defined in: [src/firestore/types.ts:100](https://github.com/jaycsantos/mini-usefirebase/blob/56242b40058a5f59fdd04c9e077dd6d913734627/src/firestore/types.ts#L100)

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
| <a id="data"></a> `data?`          | `T`               | The document data                                                                    | [src/firestore/types.ts:103](https://github.com/jaycsantos/mini-usefirebase/blob/56242b40058a5f59fdd04c9e077dd6d913734627/src/firestore/types.ts#L103) |
| <a id="error"></a> `error`         | `null` \| `Error` | Any error that occurred during the operation.                                        | [src/common/types.ts:32](https://github.com/jaycsantos/mini-usefirebase/blob/56242b40058a5f59fdd04c9e077dd6d913734627/src/common/types.ts#L32)         |
| <a id="isloading"></a> `isLoading` | `boolean`         | Whether the operation is currently loading.                                          | [src/common/types.ts:30](https://github.com/jaycsantos/mini-usefirebase/blob/56242b40058a5f59fdd04c9e077dd6d913734627/src/common/types.ts#L30)         |
| <a id="retry"></a> `retry`         | () => `void`      | Forces the operation to retry. Clears any previous error and sets isLoading to true. | [src/common/types.ts:46](https://github.com/jaycsantos/mini-usefirebase/blob/56242b40058a5f59fdd04c9e077dd6d913734627/src/common/types.ts#L46)         |
| <a id="snapshot"></a> `snapshot`   | `null` \| `S`     | The Firestore snapshot                                                               | [src/firestore/types.ts:105](https://github.com/jaycsantos/mini-usefirebase/blob/56242b40058a5f59fdd04c9e077dd6d913734627/src/firestore/types.ts#L105) |
