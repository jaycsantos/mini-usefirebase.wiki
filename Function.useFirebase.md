[mini-usefirebase](../wiki/globals) / useFirebase

# Function: useFirebase()

> **useFirebase**(): () => `FirebaseApp` \| `undefined`

Defined in: [src/useFirebase.ts:80](https://github.com/jaycsantos/mini-usefirebase/blob/0b98db0544f0e73b3d5e4dc2f0eb4d5b6fd79e2c/src/useFirebase.ts#L80)

A custom hook that provides access to the Firebase application context.
This hook must be used within a component that is wrapped by a FirebaseAppContext.Provider.

This is used as fallback for firebase hooks if app is not explicitly provided.

## Returns

`Function`

A function that returns the Firebase app instance.

### Returns

`FirebaseApp` \| `undefined`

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
