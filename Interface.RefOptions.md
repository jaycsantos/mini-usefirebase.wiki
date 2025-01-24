[mini-usefirebase](../wiki/globals) / RefOptions

# Interface: RefOptions\<T\>

Defined in: [src/firestore/types.ts:82](https://github.com/jaycsantos/mini-usefirebase/blob/909ea4afd0624c2c72fd2a8611349ffa5b1cbf55/src/firestore/types.ts#L82)

Options for the `useDocRef` hook.
FirestoreRefOptions<T>

## Type Parameters

| Type Parameter | Default type   | Description                                     |
| -------------- | -------------- | ----------------------------------------------- |
| `T`            | `DocumentData` | The type of document data if converter is used. |

## Properties

| Property                            | Type                                  | Description                                                                                  | Defined in                                                                                                                                           |
| ----------------------------------- | ------------------------------------- | -------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| <a id="app"></a> `app?`             | `FirebaseApp`                         | The Firebase application instance                                                            | [src/common/types.ts:16](https://github.com/jaycsantos/mini-usefirebase/blob/909ea4afd0624c2c72fd2a8611349ffa5b1cbf55/src/common/types.ts#L16)       |
| <a id="cache"></a> `cache?`         | [`RefCache`](../wiki/Enumeration.RefCache) | The cache strategy to use for listening or fetching Firestore data. Defaults to "liveServer" | [src/firestore/types.ts:87](https://github.com/jaycsantos/mini-usefirebase/blob/909ea4afd0624c2c72fd2a8611349ffa5b1cbf55/src/firestore/types.ts#L87) |
| <a id="converter"></a> `converter?` | `FirestoreDataConverter`\<`T`\>       | Data converter for the document reference.                                                   | [src/firestore/types.ts:85](https://github.com/jaycsantos/mini-usefirebase/blob/909ea4afd0624c2c72fd2a8611349ffa5b1cbf55/src/firestore/types.ts#L85) |
| <a id="db"></a> `db?`               | `Firestore`                           | The Firestore instance                                                                       | [src/firestore/types.ts:72](https://github.com/jaycsantos/mini-usefirebase/blob/909ea4afd0624c2c72fd2a8611349ffa5b1cbf55/src/firestore/types.ts#L72) |
