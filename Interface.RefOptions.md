[mini-usefirebase](../wiki/globals) / RefOptions

# Interface: RefOptions\<T\>

Defined in: [src/firestore/types.ts:94](https://github.com/jaycsantos/mini-usefirebase/blob/dedbc9f451563c4fc6fe894a3a9647431e731a15/src/firestore/types.ts#L94)

Options for the `useDocRef` hook.
FirestoreRefOptions<T>

## Type Parameters

| Type Parameter | Default type   | Description                                     |
| -------------- | -------------- | ----------------------------------------------- |
| `T`            | `DocumentData` | The type of document data if converter is used. |

## Properties

| Property                            | Type                                  | Description                                                                                  | Defined in                                                                                                                                           |
| ----------------------------------- | ------------------------------------- | -------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| <a id="app"></a> `app?`             | `string` \| `FirebaseApp`             | Firebase App instance or app name                                                            | [src/common/types.ts:16](https://github.com/jaycsantos/mini-usefirebase/blob/dedbc9f451563c4fc6fe894a3a9647431e731a15/src/common/types.ts#L16)       |
| <a id="cache"></a> `cache?`         | [`RefCache`](../wiki/Enumeration.RefCache) | The cache strategy to use for listening or fetching Firestore data. Defaults to "liveServer" | [src/firestore/types.ts:99](https://github.com/jaycsantos/mini-usefirebase/blob/dedbc9f451563c4fc6fe894a3a9647431e731a15/src/firestore/types.ts#L99) |
| <a id="converter"></a> `converter?` | `FirestoreDataConverter`\<`T`\>       | Data converter for the document reference.                                                   | [src/firestore/types.ts:97](https://github.com/jaycsantos/mini-usefirebase/blob/dedbc9f451563c4fc6fe894a3a9647431e731a15/src/firestore/types.ts#L97) |
| <a id="db"></a> `db?`               | `Firestore`                           | Firestore instance                                                                           | [src/firestore/types.ts:84](https://github.com/jaycsantos/mini-usefirebase/blob/dedbc9f451563c4fc6fe894a3a9647431e731a15/src/firestore/types.ts#L84) |
