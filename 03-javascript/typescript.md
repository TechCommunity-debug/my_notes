# TypeScript

## How comfortable are you with TypeScript types? Can you explain the difference between an interface and a type?

- I’m `very comfortable with TypeScript`, and I use it daily for defining component props, API responses, and utility functions.
- The main difference is that `interface` is best for `defining object shapes` and can be `extended`.

```ts
interface UserProps {
  name: string;
}
```

- while `type` is `more flexible` — it can define `unions`, `intersections`, and `primitives`.

```ts
type Status = "loading" | "success" | "error";
type Response<T> = T | null;
```

- I usually use `interfaces for React props` and `types when I need advanced type compositions`.

---

## How do you type React component props and state?

- I use TypeScript `interfaces` or `types` to define the shape of my component props and state for better clarity and IntelliSense.
- For `functional components`, I usually define a Props interface and pass it as a generic to `React.FC<Props>`.
- For `state`, I use useState with a generic type (e.g., `useState<number>(0)`), which ensures type safety for updates.

---

## What’s a generic in TypeScript? Could you give an example of when you’d use one?

- `Generics let you create reusable components or functions that can work with different data types while maintaining type safety`.
- Instead of fixing a type, you define a type variable (like `<T>`) that gets replaced with the actual type when used.
- I often use generics in utility functions, custom hooks, or API response types where the data shape can vary.

---

## How do you deal with API responses when types aren’t defined or are inconsistent?

- When API responses don’t have defined types, I first try to `create my own TypeScript interfaces based on the expected shape of the data`.
- If the `API is inconsistent`, I use `optional chaining (?.)`.

---

## How would you type a function that accepts an array of objects and returns an array of a specific property?

```ts
function extractProperty<T, K extends keyof T>(arr: T[], key: K): T[K][] {
  return arr.map((item) => item[key]);
}
```
