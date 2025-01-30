[mini-usefirebase](../wiki/globals) / RefResult

# Interface: RefResult\<T, S\>

Defined in: [src/firestore/types.ts:112](https://github.com/jaycsantos/mini-usefirebase/blob/dedbc9f451563c4fc6fe894a3a9647431e731a15/src/firestore/types.ts#L112)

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
| <a id="data"></a> `data?`          | `T`               | The document data                                                                    | [src/firestore/types.ts:115](https://github.com/jaycsantos/mini-usefirebase/blob/dedbc9f451563c4fc6fe894a3a9647431e731a15/src/firestore/types.ts#L115) |
| <a id="error"></a> `error`         | `null` \| `Error` | Any error that occurred during the operation.                                        | [src/common/types.ts:32](https://github.com/jaycsantos/mini-usefirebase/blob/dedbc9f451563c4fc6fe894a3a9647431e731a15/src/common/types.ts#L32)         |
| <a id="isloading"></a> `isLoading` | `boolean`         | Whether the operation is currently loading.                                          | [src/common/types.ts:30](https://github.com/jaycsantos/mini-usefirebase/blob/dedbc9f451563c4fc6fe894a3a9647431e731a15/src/common/types.ts#L30)         |
| <a id="retry"></a> `retry`         | () => `void`      | Forces the operation to retry. Clears any previous error and sets isLoading to true. | [src/common/types.ts:45](https://github.com/jaycsantos/mini-usefirebase/blob/dedbc9f451563c4fc6fe894a3a9647431e731a15/src/common/types.ts#L45)         |
| <a id="snapshot"></a> `snapshot`   | `null` \| `S`     | The Firestore snapshot                                                               | [src/firestore/types.ts:117](https://github.com/jaycsantos/mini-usefirebase/blob/dedbc9f451563c4fc6fe894a3a9647431e731a15/src/firestore/types.ts#L117) |
