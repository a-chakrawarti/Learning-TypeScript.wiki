## Type Assertions

1. Prefix the variable with angle brackets

```typescript
let message; // type any
message = "abc";
let endsWithC = (<string>message).endsWith("c");
```

2. as Type

```typescript
let message; // type any
message = "abc";
let endsWithC = (message as string).endsWith("f");
```

```typescript
let name: string = "Anonymous";
// name = 'Anonymous' // This will throw an error before transpiling
let age: number = 63;
let isSeniorCitizen: boolean = true;
```

- This helps with static type checking that prevents devs from making mistakes.
- Intellisense: shows only type related property and methods. Example: on doing `age.` will show only number type methods and property.
- `null` and `undefined` are classified as subtypes of all other types. Example

```typescript
let name: string = undefined;
let age: number = null;
```
