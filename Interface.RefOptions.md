[mini-usefirebase](../wiki/globals) / RefOptions

# Interface: RefOptions\<T\>

Defined in: [src/firestore/types.ts:82](https://github.com/jaycsantos/useFirebase/blob/d03526277268cb3bd514d96d527e1fbf246e90a8/src/firestore/types.ts#L82)

Options for the `useDocRef` hook.
FirestoreRefOptions<T>

## Type Parameters

| Type Parameter | Default type   | Description                                     |
| -------------- | -------------- | ----------------------------------------------- |
| `T`            | `DocumentData` | The type of document data if converter is used. |

## Properties

| Property                            | Type                                  | Description                                                                                  | Defined in                                                                                                                                      |
| ----------------------------------- | ------------------------------------- | -------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| <a id="app"></a> `app?`             | `FirebaseApp`                         | The Firebase application instance                                                            | [src/types.ts:15](https://github.com/jaycsantos/useFirebase/blob/d03526277268cb3bd514d96d527e1fbf246e90a8/src/types.ts#L15)                     |
| <a id="cache"></a> `cache?`         | [`RefCache`](../wiki/Enumeration.RefCache) | The cache strategy to use for listening or fetching Firestore data. Defaults to "liveServer" | [src/firestore/types.ts:86](https://github.com/jaycsantos/useFirebase/blob/d03526277268cb3bd514d96d527e1fbf246e90a8/src/firestore/types.ts#L86) |
| <a id="converter"></a> `converter?` | `FirestoreDataConverter`\<`T`\>       | Data converter for the document reference.                                                   | [src/firestore/types.ts:84](https://github.com/jaycsantos/useFirebase/blob/d03526277268cb3bd514d96d527e1fbf246e90a8/src/firestore/types.ts#L84) |
| <a id="db"></a> `db?`               | `Firestore`                           | The Firestore instance                                                                       | [src/firestore/types.ts:72](https://github.com/jaycsantos/useFirebase/blob/d03526277268cb3bd514d96d527e1fbf246e90a8/src/firestore/types.ts#L72) |
