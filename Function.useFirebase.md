[mini-usefirebase](../wiki/globals) / useFirebase

# Function: useFirebase()

> **useFirebase**(): () => `FirebaseApp`

Defined in: [src/useFirebase.ts:80](https://github.com/jaycsantos/useFirebase/blob/d03526277268cb3bd514d96d527e1fbf246e90a8/src/useFirebase.ts#L80)

A custom hook that provides access to the Firebase application context.
This hook must be used within a component that is wrapped by a FirebaseAppContext.Provider.

This is used as fallback for firebase hooks if app is not explicitly provided.

## Returns

`Function`

A function that returns the Firebase app instance.

### Returns

`FirebaseApp`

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
