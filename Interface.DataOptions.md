[mini-usefirebase](../wiki/globals) / DataOptions

# Interface: DataOptions

Defined in: [src/database/types.ts:31](https://github.com/jaycsantos/mini-usefirebase/blob/2190991fc3eeedf92144a36f0e9a15ad3a55c5a2/src/database/types.ts#L31)

Options for related Realtime Database hooks.
DataOptions<T>

## See

- [useData](../wiki/Function.useData)

## Properties

| Property                          | Modifier   | Type                      | Description                                                | Defined in                                                                                                                                         |
| --------------------------------- | ---------- | ------------------------- | ---------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| <a id="app"></a> `app?`           | `public`   | `string` \| `FirebaseApp` | Firebase App instance or app name                          | [src/common/types.ts:16](https://github.com/jaycsantos/mini-usefirebase/blob/2190991fc3eeedf92144a36f0e9a15ad3a55c5a2/src/common/types.ts#L16)     |
| <a id="database"></a> `database?` | `public`   | `string` \| `Database`    | firebase database instance to use or database url          | [src/database/types.ts:11](https://github.com/jaycsantos/mini-usefirebase/blob/2190991fc3eeedf92144a36f0e9a15ad3a55c5a2/src/database/types.ts#L11) |
| <a id="onlyonce"></a> `onlyOnce?` | `readonly` | `boolean`                 | Whether to remove the listener after its first invocation. | node_modules/@firebase/database/dist/public.d.ts:409                                                                                               |
