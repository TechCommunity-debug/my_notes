# React

## Introduction

### What attracted you to frontend development, and particularly React?

- I’ve always been drawn to the visual and interactive side of software. Frontend development gives me that instant feedback when I make changes and see them come to life in the browser.

When I discovered React, I really liked how it made UI development more structured — the component-based approach, reusability, and how it manages state efficiently.
It makes complex interfaces much easier to maintain and scale. Plus, the ecosystem around React is very active, so it’s exciting to keep learning new patterns and libraries.

---

## Authentication & Authorization

### Authentication

#### Part I: Initial login

1. `initializeTenant()` call without auth.
2. `initializeTenant()` calls `initialize()` which creates the shared `axiosInstance` with baseURL and req & resp interceptors.
3. Request interceptor: reads `localStorage["token"]` and sets `Authorization: Bearer <token>` on every request. When there's no token, it sends `Bearer null`.
4. Response interceptor: handles 401s by refreshing the token.
5. React renders. User opens a protected page while signed out.
6. Every protected route is wrapped one by one by `RequireAuth` > `useIsAuthenticated()` > This only checks the browser: is there a token, and has it not expired? If not found/expired token navigate to login. (`App.tsx` tells it where to look, with `<AuthProvider authType={"localstorage"} authName={"token"} refresh={refreshApi}>`).
7. It decodes the role from the token (`useCurrentUser`, then `isAdmin`), and anyone who isn't an admin goes to `/403`.
8. The user signs in on `/login` > API call made to backend > It uses plain axios, not `axiosInstance`, on purpose. That way the request interceptor doesn't add `Bearer null`, and the response interceptor doesn't treat a wrong password (401) as an expired token. > backend returns > `{ token, refreshToken }`.
9. Frontend after receiving token > `decodeTokenToUser(token)` reads the JWT claims into `{ id, email, name, role, tenant }`.
10. `useSignIn()` from react-auth-kit stores everything in localStorage.

#### Part II: Staying signed in (two refresh paths)

- The refresh endpoint takes the access token whether it has expired or not, plus a refresh token that must still be valid.

**A: Timed refresh, every 30 minutes (`api/refreshApi.ts`, run by react-auth-kit)**

- This is because user need not to login each 30 min. (But refresh token will expire in 30 days, then need to login again).

**B: Refresh after a 401 (axios interceptor)**

- Safety net.

#### Part III: Sign out

- `signOut()` // react-auth-kit removes the token entries from localStorage.

#### Libs involved

1. `react-auth-kit`: To manage token storage and refetching.
   - AuthProvider, createRefresh, useAuthHeader, useAuthUser, useIsAuthenticated, useSignIn, useSignOut.
2. AxiosInstance with req, resp interceptor for token passing in request and catching token error in response.

### Authorization

- From the token in localStorage read `{ id, email, name, role, tenant }` via `useCurrentUser()`.
- `import jwtDecode, { JwtPayload } from "jwt-decode"` > For parsing JWT token.

---

## Core React

### How do you usually structure a React project?

I aim for clarity, scalability, and maintainability. I usually start by organizing the project into a few main folders:

1. `src/components/` – For reusable UI components, usually broken down into common (buttons, inputs) and feature-specific components.
2. `src/pages/` – For components that represent full pages or routes in the app.
3. `src/hooks/` – For custom hooks that encapsulate reusable logic.
4. `src/services/` or `api/` – For API calls or service functions that interact with backend endpoints.
5. `src/context/` or `store/` – For state management (Context API, Redux, or Zustand, depending on project needs).
6. `src/utils/` – For utility functions, constants, or helper methods.
7. `src/styles/` – For global styles or CSS-in-JS themes.

### Can you explain the difference between functional and class components? Which do you prefer, and why?

- In React, `class components` are classes that `extend React.Component`. They have access to `lifecycle methods` like `componentDidMount`, `componentDidUpdate`, and `componentWillUnmount`, and they manage state using `this.state` and update it via `this.setState()`. They were traditionally used when state or lifecycle logic was needed.
- `Functional components`, on the other hand, are plain JavaScript functions that `return JSX`. Originally, they were stateless, but with the introduction of React Hooks (like useState, useEffect, etc.), functional components can now `manage state and handle side effects` just like class components. Hooks also allow for better code reuse and separation of concerns.
- Personally, `I prefer functional components` because they lead to `cleaner, more readable code`, and `Hooks make it easier to manage state and lifecycle logic without the boilerplate of this`. They also make testing simpler, and the React community is moving toward functional components as the standard.

### What are React hooks? Can you give me examples of a few you use often?

React Hooks are functions that let you use state and other React features in functional components.

- `useState` for managing local state,
- `useEffect` for side effects like fetching data,
- `useContext` for accessing global state, and
- `useRef` for accessing DOM elements or keeping values between renders.

### When would you use useMemo or useCallback? What problems do they solve?

- `useMemo` and `useCallback` are React hooks used to `optimize performance by preventing unnecessary calculations or re-renders`.
- I use `useMemo` to `memoize expensive computations` so they don’t run on every render, and
- `useCallback` to `memoize functions so they don’t trigger re-renders of child components unnecessarily`. They help keep the UI fast and reduce wasted computation, especially in large or frequently updating components.

### How do you handle state management?

- I usually start with `local state using useState or useReducer` for `component-level logic`.
- For `global state`, I prefer `React Context for simpler apps` and `Redux or Zustand for larger applications where state changes are frequent and complex`.
- I choose the tool based on the app’s size and complexity, aiming for clarity, maintainability, and minimal boilerplate.

### How do you handle state management in your projects — do you use React Context, Redux, Zustand, or something else?

- In my project, we `didn’t have to manage complex state`, so we primarily used `React Context API` for state management.
- It worked well for sharing data like user settings and themes across the app, and kept the code simple and maintainable.

### How would you handle a scenario where a component re-renders too often?

- If a component is re-rendering too often, `I first try to identify what’s causing the unnecessary re-renders`.
- I will add console.log to each component.
- I would use `React DevTools Profiler` to pinpoint the source, and
- Then optimize by memoizing values with `useMemo`, memoizing functions with `useCallback`, or `wrapping child components with React.memo`.
- I ensure state is kept in the right place and try not to create new objects or functions unless needed.

---

## Problem Solving & Practical Scenarios

### Suppose a page loads slowly because a large list (say 1,000 items) needs to render. How would you improve performance?

- If possible, I’d `paginate` or `lazy-load` data instead of rendering all 1,000 items at once.
- We can also use `list virtualization` (with libraries like `react-window` or `react-virtualized`) so only the visible items render in the DOM at a time.

> Normally, if you have 1,000 list items and you render them all at once, React creates 1,000 DOM nodes — even though the user can only see, say, 10–20 items on the screen at a time.
>
> `Virtualization` solves this by `only rendering the items that are visible within the viewport` — `plus a small buffer above and below` for smooth scrolling.

### You have a form with 10 fields that need validation — how would you design it in React?

- I’d use a schema validation library like `Yup` to define validation rules in one place and integrate it with the form library like `Formik`.
- For simple forms, I’d use `controlled components` with `useState or useReducer`, but for 10 fields, I’d prefer a form library like react-hook-form for better performance and cleaner validation.

### How do you handle errors from an API call in the UI?

- I wrap API calls in `try/catch blocks` and store the `error state using useState` (e.g., error, loading, data).
- In the UI, I `conditionally render error messages` or fallback components so users get clear feedback without the app crashing with `toaster notifications`.

### How do you usually test your components? (e.g. Jest, React Testing Library)

- I primarily use Jest for unit testing and React Testing Library to test components in a way that simulates user behavior.
- I focus on testing component rendering, user interactions, and side effects, rather than implementation details.

---

## Frontend Ecosystem / Real-World Experience

### What build tools or bundlers have you used (Vite, Webpack, CRA)?

- `Vite`: I like it for its extremely `fast development server`, which makes iterating on projects very smooth. I’ve configured it for `React and TypeScript` projects, `including aliasing, environment variables, and code splitting`.
- `Webpack`: I’ve used it extensively in larger projects that `require custom configurations`, `such as optimizing bundle sizes`, `setting up loaders for images or CSS`, and implementing `tree-shaking` or `code splitting`.

### Have you worked with any component libraries like Material UI, Chakra UI, or Ant Design?

- Yes, I’ve worked with `Material UI` to build responsive and consistent UI components quickly.
- I usually use pre-built components for `forms`, `buttons`, and `layouts`, and customize themes to match the project’s design system.
- Using these libraries helps `speed up development`, ensures accessibility, and keeps the `UI consistent` across the app.

### What’s your process for making a web app responsive and cross-browser compatible?

- I start with `mobile-first` CSS using `flexbox`, CSS `grid`, and responsive units like `%` and `rem` to ensure layouts scale across screen sizes.
- I use `media queries` for `breakpoints`.
- For cross-browser compatibility, I test in major browsers,

### Do you have any experience with CI/CD, version control (Git), or deployment on platforms like Vercel or Netlify?

- Yes, I use `Git` for `version control`, following `branching strategies` like Git Flow and making regular, `clean commits`.
- I have hands-on experience with CI/CD pipelines using GitHub Actions and `Jenkins`, `automating builds`, `tests`, and `deployments`.
- I’ve deployed projects on `AWS` and am familiar with `configuring pipelines` for smooth production releases, ensuring fast and reliable deployment.

### How do you usually communicate with backend teams? Have you worked with REST or GraphQL APIs?

- I `communicate` with backend teams through regular `standups`, `Slack`, and `shared documentation` to clarify `API requirements`, `endpoints`, and `data formats`.
- I’ve worked extensively with `REST APIs`, often using tools like `Postman for testing` and `Axios for making requests` from the frontend.

---

## Code Quality & Collaboration

### How do you ensure your code is clean and maintainable?

- I adhere to coding standards (`like ESLint, Prettier`) and always ensure the code is well-commented, especially in complex areas.
- I also write `unit tests` and `integration tests` to catch issues early, and regularly refactor code to improve readability and performance.
- I follow best practices like `writing modular`, `reusable components`, `using descriptive names`, and `keeping functions small and focused`.

### How do you handle code reviews — both giving and receiving feedback?

- When receiving feedback, I stay open-minded and view it as an opportunity to improve my skills. I ask for clarification when needed and apply the feedback iteratively to avoid making the same mistakes.
- When giving feedback, I check if things need any change then provide it.

### What’s your approach when you join an existing codebase that’s unfamiliar or messy?

- I start by getting familiar with the project structure and reading through any `available documentation` or `README files` `to understand the general flow`.
- I focus on understanding key components and features by exploring the code and running the app locally.
- After that I will find areas of refactoring and improvements and work on it.

### How do you manage deadlines or multiple tasks when priorities shift?

- I start by prioritizing tasks based on their impact and deadlines.
- I stay organized by breaking larger tasks into smaller, manageable chunks and staying flexible while keeping a focus on quality and deadlines.
- When priorities shift, I quickly reassess the timeline, communicate with stakeholders or teammates, and adjust my workload to ensure critical tasks are completed first.

---

## Soft Skills / Communication

### When you’re stuck on a problem, what’s your process to resolve it before escalating?

- I’ll use debugging tools like React DevTools, console.log, or network inspector to pinpoint the root cause before considering escalating to the team.
- I then check the `documentation` (for `libraries`, `frameworks`, etc.), and search for solutions on `Stack Overflow`, `GitHub`, or related resources to see if anyone has faced a similar issue.

### How do you stay updated with new changes in React or frontend trends?

- I follow `React’s official blog` and `React Twitter accounts` to get updates directly from the community and React core team.
- Joined various `Discord channels` and follow various `YouTube channels`.

### Have you worked in a remote/distributed team before? How do you ensure clear communication?

- Yes, I’ve worked with remote teams and use `Slack` for regular check-ins, team syncs, and problem-solving sessions.
- Also used `JIRA` to keep track of tasks the team is working on.
- And if required, then connect through `Google Meet` or `Slack huddle`.

---

## Cultural Fit

### What kind of projects excite you most?

- I’m most excited about building `interactive`, user-focused web apps where I can work on `UI/UX` and ensure a seamless user experience.
- I enjoy `tackling complex challenges` like `performance optimization`, `state management`, and making sure the app `works well across devices`.
- Projects where I can `learn new technologies` and `continuously improve my skills` while delivering real value to users really motivate me.

### Where do you see yourself growing — more into frontend specialization, full-stack, or architecture?

- Right now, I’m excited about `deepening my expertise in frontend development`, especially in React and TypeScript.
- In the future, I see myself becoming a stronger contributor to `architecture` and `helping to design scalable, maintainable frontend solutions`.

### Do you have any questions about our team, workflow, or expectations?

- Team Collaboration & Tools.
- Development Workflow.
- Code Review Process.
- Testing & Quality Assurance.
- Version Control & Branching Strategy.

---

## Quick Technical Checks

### Build a simple TodoList component or discuss how to structure one.

- Define the data structure (interface): You’ll need a structure to hold each todo item.

```ts
interface Todo {
  id: number;
  text: string;
  completed: boolean;
}
```

- Component structure: You’ll have a `parent TodoList` component that manages state (the list of todos), and each `individual TodoItem component` that displays a single todo.
- `State management`: For managing todos, we can use React’s useState hook.

#### UI

- `Input field`: For adding new todos.
- `Add button`: Adds a new todo to the list.
- `Todo list`: Displays the todos, each with a delete button and the ability to toggle completion by clicking the todo text.

#### Functions

- `addTodo`: Adds a new todo item to the state.
- `toggleTodo`: Toggles the completed status when a user clicks on the todo.
- `deleteTodo`: Removes a todo from the list.
