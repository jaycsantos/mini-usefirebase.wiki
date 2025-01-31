[mini-usefirebase](../wiki/globals) / RefCache

# Enumeration: RefCache

Defined in: [src/firestore/types.ts:18](https://github.com/jaycsantos/mini-usefirebase/blob/129e56362f86bf1bb626b32535cff1709d99955f/src/firestore/types.ts#L18)

Controls data fetching strategy for Firestore operations

## Example

```typescript
const { data } = useDoc('posts/1', { cache: RefCache.realtime });
```

## Enumeration Members

| Enumeration Member                                   | Value                  | Description                                                                                                                                                                                             | Defined in                                                                                                                                           |
| ---------------------------------------------------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| <a id="livecache"></a> `liveCache`                   | `"liveCache"`          | Subscribes to real-time changes from cache only.                                                                                                                                                        | [src/firestore/types.ts:32](https://github.com/jaycsantos/mini-usefirebase/blob/129e56362f86bf1bb626b32535cff1709d99955f/src/firestore/types.ts#L32) |
| <a id="livecachemetadata"></a> `liveCacheMetadata`   | `"liveCacheMetadata"`  | Subscribes to real-time changes from cache only including metadata changes.                                                                                                                             | [src/firestore/types.ts:37](https://github.com/jaycsantos/mini-usefirebase/blob/129e56362f86bf1bb626b32535cff1709d99955f/src/firestore/types.ts#L37) |
| <a id="liveserver"></a> `liveServer`                 | `"liveServer"`         | Subscribes to real-time changes. Default value.                                                                                                                                                         | [src/firestore/types.ts:22](https://github.com/jaycsantos/mini-usefirebase/blob/129e56362f86bf1bb626b32535cff1709d99955f/src/firestore/types.ts#L22) |
| <a id="liveservermetadata"></a> `liveServerMetadata` | `"liveServerMetadata"` | Subscribes to real-time changes including metadata changes.                                                                                                                                             | [src/firestore/types.ts:27](https://github.com/jaycsantos/mini-usefirebase/blob/129e56362f86bf1bb626b32535cff1709d99955f/src/firestore/types.ts#L27) |
| <a id="one"></a> `one`                               | `"one"`                | Fetch from server first, falls back to cache if server unavailable Default behavior for most Firestore operations.                                                                                      | [src/firestore/types.ts:44](https://github.com/jaycsantos/mini-usefirebase/blob/129e56362f86bf1bb626b32535cff1709d99955f/src/firestore/types.ts#L44) |
| <a id="onecache"></a> `oneCache`                     | `"oneCache"`           | Only fetches from cache, error if cache miss. Useful for offline-only applications                                                                                                                      | [src/firestore/types.ts:65](https://github.com/jaycsantos/mini-usefirebase/blob/129e56362f86bf1bb626b32535cff1709d99955f/src/firestore/types.ts#L65) |
| <a id="onecacheandserver"></a> `oneCacheAndServer`   | `"oneCacheAndServer"`  | Fetches from both cache and server. Uses cache data first then updates with server data. Useful for performant UIs that need to display cached data immediately but also want to update with fresh data | [src/firestore/types.ts:58](https://github.com/jaycsantos/mini-usefirebase/blob/129e56362f86bf1bb626b32535cff1709d99955f/src/firestore/types.ts#L58) |
| <a id="onecacheorserver"></a> `oneCacheOrServer`     | `"oneCacheOrServer"`   | Fetch from cache first, falls back to server only if cache miss. Useful for optimizing read performance                                                                                                 | [src/firestore/types.ts:51](https://github.com/jaycsantos/mini-usefirebase/blob/129e56362f86bf1bb626b32535cff1709d99955f/src/firestore/types.ts#L51) |
| <a id="oneserver"></a> `oneServer`                   | `"oneServer"`          | Only fetches from server, error if server unreachable. Useful when fresh data is critical                                                                                                               | [src/firestore/types.ts:72](https://github.com/jaycsantos/mini-usefirebase/blob/129e56362f86bf1bb626b32535cff1709d99955f/src/firestore/types.ts#L72) |
