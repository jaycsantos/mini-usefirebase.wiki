[mini-usefirebase](../wiki/globals) / RefCache

# Enumeration: RefCache

Defined in: [src/firestore/types.ts:18](https://github.com/jaycsantos/mini-usefirebase/blob/56242b40058a5f59fdd04c9e077dd6d913734627/src/firestore/types.ts#L18)

Controls data fetching strategy for Firestore operations

## Example

```typescript
const { data } = useDoc('posts/1', { cache: RefCache.realtime });
```

## Enumeration Members

| Enumeration Member                                   | Value                  | Description                                                                                                                                                                                             | Defined in                                                                                                                                           |
| ---------------------------------------------------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| <a id="liveserver"></a> `liveServer`                 | `"liveServer"`         | Subscribes to real-time changes. Default value.                                                                                                                                                         | [src/firestore/types.ts:22](https://github.com/jaycsantos/mini-usefirebase/blob/56242b40058a5f59fdd04c9e077dd6d913734627/src/firestore/types.ts#L22) |
| <a id="liveservermetadata"></a> `liveServerMetadata` | `"liveServerMetadata"` | Subscribes to real-time changes including metadata changes.                                                                                                                                             | [src/firestore/types.ts:27](https://github.com/jaycsantos/mini-usefirebase/blob/56242b40058a5f59fdd04c9e077dd6d913734627/src/firestore/types.ts#L27) |
| <a id="one"></a> `one`                               | `"one"`                | Fetch from server first, falls back to cache if server unavailable Default behavior for most Firestore operations.                                                                                      | [src/firestore/types.ts:34](https://github.com/jaycsantos/mini-usefirebase/blob/56242b40058a5f59fdd04c9e077dd6d913734627/src/firestore/types.ts#L34) |
| <a id="onecache"></a> `oneCache`                     | `"oneCache"`           | Only fetches from cache, error if cache miss. Useful for offline-only applications                                                                                                                      | [src/firestore/types.ts:55](https://github.com/jaycsantos/mini-usefirebase/blob/56242b40058a5f59fdd04c9e077dd6d913734627/src/firestore/types.ts#L55) |
| <a id="onecacheandserver"></a> `oneCacheAndServer`   | `"oneCacheAndServer"`  | Fetches from both cache and server. Uses cache data first then updates with server data. Useful for performant UIs that need to display cached data immediately but also want to update with fresh data | [src/firestore/types.ts:48](https://github.com/jaycsantos/mini-usefirebase/blob/56242b40058a5f59fdd04c9e077dd6d913734627/src/firestore/types.ts#L48) |
| <a id="onecacheorserver"></a> `oneCacheOrServer`     | `"oneCacheOrServer"`   | Fetch from cache first, falls back to server only if cache miss. Useful for optimizing read performance                                                                                                 | [src/firestore/types.ts:41](https://github.com/jaycsantos/mini-usefirebase/blob/56242b40058a5f59fdd04c9e077dd6d913734627/src/firestore/types.ts#L41) |
| <a id="oneserver"></a> `oneServer`                   | `"oneServer"`          | Only fetches from server, error if server unreachable. Useful when fresh data is critical                                                                                                               | [src/firestore/types.ts:62](https://github.com/jaycsantos/mini-usefirebase/blob/56242b40058a5f59fdd04c9e077dd6d913734627/src/firestore/types.ts#L62) |
