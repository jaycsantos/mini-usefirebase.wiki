[mini-usefirebase](../wiki/globals) / RefOptions

# Interface: RefOptions\<T\>

Defined in: [src/firestore/types.ts:95](https://github.com/jaycsantos/mini-usefirebase/blob/dc048b334cbfd46c07da8b629f4017ec2795645e/src/firestore/types.ts#L95)

Options for related Firestore reference hooks.
FirestoreRefOptions<T>

## Type Parameters

| Type Parameter | Default type   | Description                                     |
| -------------- | -------------- | ----------------------------------------------- |
| `T`            | `DocumentData` | The type of document data if converter is used. |

## Properties

| Property                            | Type                                  | Description                                                                                  | Defined in                                                                                                                                             |
| ----------------------------------- | ------------------------------------- | -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| <a id="app"></a> `app?`             | `string` \| `FirebaseApp`             | Firebase App instance or app name                                                            | [src/common/types.ts:16](https://github.com/jaycsantos/mini-usefirebase/blob/dc048b334cbfd46c07da8b629f4017ec2795645e/src/common/types.ts#L16)         |
| <a id="cache"></a> `cache?`         | [`RefCache`](../wiki/Enumeration.RefCache) | The cache strategy to use for listening or fetching Firestore data. Defaults to "liveServer" | [src/firestore/types.ts:100](https://github.com/jaycsantos/mini-usefirebase/blob/dc048b334cbfd46c07da8b629f4017ec2795645e/src/firestore/types.ts#L100) |
| <a id="converter"></a> `converter?` | `FirestoreDataConverter`\<`T`\>       | Data converter for the document reference.                                                   | [src/firestore/types.ts:98](https://github.com/jaycsantos/mini-usefirebase/blob/dc048b334cbfd46c07da8b629f4017ec2795645e/src/firestore/types.ts#L98)   |
| <a id="firestore"></a> `firestore?` | `Firestore`                           | Firestore instance                                                                           | [src/firestore/types.ts:84](https://github.com/jaycsantos/mini-usefirebase/blob/dc048b334cbfd46c07da8b629f4017ec2795645e/src/firestore/types.ts#L84)   |
