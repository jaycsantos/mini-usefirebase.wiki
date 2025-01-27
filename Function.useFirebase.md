[mini-usefirebase](../wiki/globals) / useFirebase

# Function: useFirebase()

> **useFirebase**(`options`?: \{ `app`: `string` \| `FirebaseApp`; \}): `FirebaseApp` \| `undefined`

Defined in: [src/useFirebase.ts:83](https://github.com/jaycsantos/mini-usefirebase/blob/56242b40058a5f59fdd04c9e077dd6d913734627/src/useFirebase.ts#L83)

A custom hook that provides access to the Firebase application context.
This hook must be used within a component that is wrapped by a FirebaseAppContext.Provider.

This is used as fallback for firebase hooks if app is not explicitly provided.

## Parameters

| Parameter      | Type                                    | Description                                          |
| -------------- | --------------------------------------- | ---------------------------------------------------- |
| `options`?     | \{ `app`: `string` \| `FirebaseApp`; \} | Optional configuration object                        |
| `options.app`? | `string` \| `FirebaseApp`               | The Firebase application instance or name of the app |

## Returns

`FirebaseApp` \| `undefined`

A function that returns the Firebase app instance.

## Throws

If return function is called and hook was used outside of a FirebaseProvider context.

## Example

```tsx
function App() {
  return (
    <FirebaseAppContext.Provider value={{ app }}>
      <MyComponent />
    </FirebaseAppContext.Provider>
  );
}
```

Uses useFirebase internally to get the app instance automatically

```tsx
function MyComponent() {
  const { snapshot, isLoading } = useDoc('post/1');

  // or pass the app explicitly
  const { snapshot, isLoading } = useDoc('post/2', { app });
}
```

or pass the app explicitly

```tsx
function MyComponent() {
  const getApp = useFirebase();
  const app = getApp();

  const { snapshot, isLoading } = useDoc('post/2', { app });
  //...
}
```
