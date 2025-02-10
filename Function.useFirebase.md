[mini-usefirebase](../wiki/globals) / useFirebase

# Function: useFirebase()

> **useFirebase**(`options`?: \{ `app`: `string` \| `FirebaseApp`; \}): `FirebaseApp` \| `undefined`

Defined in: [src/useFirebase.ts:81](https://github.com/jaycsantos/mini-usefirebase/blob/dc048b334cbfd46c07da8b629f4017ec2795645e/src/useFirebase.ts#L81)

A custom hook that provides access to the Firebase application context.
This hook must be used within a component that is wrapped by a FirebaseAppContext.Provider.

This is used as fallback for firebase hooks if app is not explicitly provided.

## Parameters

| Parameter      | Type                                    | Description                       |
| -------------- | --------------------------------------- | --------------------------------- |
| `options`?     | \{ `app`: `string` \| `FirebaseApp`; \} |                                   |
| `options.app`? | `string` \| `FirebaseApp`               | Firebase App instance or app name |

## Returns

`FirebaseApp` \| `undefined`

A function that returns the Firebase app instance.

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
