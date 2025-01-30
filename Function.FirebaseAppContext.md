[mini-usefirebase](../wiki/globals) / FirebaseAppContext

# Function: FirebaseAppContext()

> **FirebaseAppContext**(`props`: `ProviderProps`\<`null` \| `Required`\<\{ `app`: `string` \| `FirebaseApp`; \}\>\>): `ReactNode`

Defined in: node_modules/@types/react/index.d.ts:561

React Context for providing Firebase application instance throughout the component tree.
This context should be used with a Provider component to make the Firebase app instance
available to all child components.

## Parameters

| Parameter | Type                                                                               |
| --------- | ---------------------------------------------------------------------------------- |
| `props`   | `ProviderProps`\<`null` \| `Required`\<\{ `app`: `string` \| `FirebaseApp`; \}\>\> |

## Returns

`ReactNode`

## Example

```tsx
// Wrap your components with the provider and no longer worry about passing the app instance each time
function App() {
  const app = initializeApp(config); // Initialize your Firebase app
  return (
    <FirebaseAppContext.Provider value={{ app }}>
      <YourComponents />
    </FirebaseAppContext.Provider>
  );
}
```

## See

[useFirebase](../wiki/Function.useFirebase) - Hook consumes this context
