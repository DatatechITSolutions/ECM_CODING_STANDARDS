# ECM Development Guide

Welcome to the ECM Development Guide! A comprehensive documentatio that covers the essential technologies and patterns used in our projects.

## 📚 Table of Contents

- [JavaScript](#javascript)

- [React + TypeScript](#react--typescript)

- [React Compound Components](#react-compound-components)

- [TanStack Query](#tanstack-query)

---

## JavaScript

[Back to top](#development-guide)

### Overview

This document defines the coding standards for our team when working with **Dojo** and **JavaScript**.

The goal is **consistency, readability, maintainability, and scalability**.

---

## Naming Conventions

- **Packages** → `lower-dash-case`

```ts



import  my-package  from  'my-package';





```

- **Exported default classes, interfaces, aliases, enums, and enum values** → `PascallCase`

```ts
export default class UserProfile {}

interface UserResponse {}

type UserId = string;

enum UserRole {
  Admin,

  Manager,

  Viewer,
}
```

- **Modules, public properties, variables, parameters** → `camelCase`

```ts
function getUserData(userId: string) {}

const userName = "John";
```

- **Constants** → `UPPER_CASE_WITH_UNDERSCORES`

```ts
const API_URL = "https://api.example.com";
```

- **Protected/private properties** → `_lowerCamelCase`

```ts
class Example {
  private _counter = 0;

  protected _logger: Logger;
}
```

---

## Variables

- Use `const` for values that never change.

- Use `let` for reassignable variables.

- **Never use `var`**.

✅ Example (Good):

```ts
const API_URL = "https://api.example.com";

let retryCount = 0;
```

❌ Example (Bad):

```ts
var userName = "Alice"; // Do not use var
```

## Variable names

- Avoid abbreviations unless widely understood.

```



let applicationConfig; // ✅



let appCfg; // ❌ unclear abbreviation



```

- Use **nouns for variables/objects** and **verbs for functions**.

```



const userProfile = {}; // ✅ noun



function calculateTotal() {} // ✅ verb



```

- Boolean (use the `is`, `has`, `should` and `can` prefixes)

```



const isAuthenticated = true;



const hasAccess = false;



const shouldRetry = true;



const canExecute = true;



```

- Arrays/Sets (use pluralised names or add List as suffix)

```



const users = ["Alice", "Bob"];



const productList = ["Laptop", "Phone"];



```

- Numbers (be explicit what it represents)

```



const retryCount = 3; // ✅ meaningful



const retry = 3; // ❌ vague



```

- Functions Returning Booleans (should be in a format of yes/no question)

```



function isValidUser(user: UserModel): boolean { ... }



function hasPermission(role: string): boolean { ... }



```

- Temporary Variables (Avoid single letters, except in loops)

```



for (let i = 0; i < users.length; i++) {



console.log(users[i]);



}



```

## Group related variables

```ts
const MAX_RETRIES = 3;

const API_ENDPOINT = "/users";

let retryCount = 0;

let lastResponse: Response | null = null;
```

### Declare variables where first assigned

✅ Example:

```ts
function getUser(id: string) {
  const user = users.find((u) => u.id === id);

  return user;
}
```

❌ Example:

```ts
function getUser(id: string) {
  let user;

  user = users.find((u) => u.id === id);

  return user;
}
```

## SOLID Principles

- **Single Responsibility Principle (SRP):**

```ts
// ✅ Each class has one responsibility

class UserRepository {
  getUserById(id: string) {}
}

class UserService {
  constructor(private repo: UserRepository) {}

  getUserProfile(id: string) {}
}
```

- **Open/Closed Principle (OCP):**

```ts
interface PaymentProcessor {
  process(amount: number): void;
}

class PaypalProcessor implements PaymentProcessor {
  process(amount: number) {}
}

class StripeProcessor implements PaymentProcessor {
  process(amount: number) {}
}
```

- **Liskov Substitution Principle (LSP):**

```ts
class Employee {
  calculateWorkingHours() {}
}

class Developer extends Employee {}
```

- **Interface Segregation Principle (ISP):**

```



interface UserProfileModel {



name: string;



email: string;



}





interface UserSettingsModel {



theme: "light" | "dark";



}



```

- **Dependency Inversion Principle (DIP):**

```ts
class OrderService {
  constructor(private paymentProcessor: PaymentProcessor) {}
}
```

---

## DRY Principle (Don’t Repeat Yourself)

❌ Bad:

```ts
function getUserName(user) {
  return user.firstName + "  " + user.lastName;
}

function getAdminName(admin) {
  return admin.firstName + "  " + admin.lastName;
}
```

✅ Good:

```ts
function getFullName(person: { firstName: string; lastName: string }) {
  return `${person.firstName}  ${person.lastName}`;
}
```

---

## API Requests

### Using `async/await` (preferred)

```ts
async function fetchUser(id: string) {
  try {
    const response = await fetch(`/api/users/${id}`);

    const data = await response.json();

    return data;
  } catch (error) {
    throw new Error("Failed to fetch user");
  }
}
```

### Using `.then/.catch`

```ts
fetch("/api/users/1")
  .then((response) => response.json())

  .then((data) => console.log(data))

  .catch((error) => console.error("Error:", error));
```

---

## Error Handling

```ts
try {
  const data = riskyOperation();
} catch (error) {
  throw new Error(`Operation failed: ${error}`);
} finally {
  cleanup();
}
```

---

## Correct Usage of `this`

- Avoid losing `this` context by using arrow functions.

✅ Good:

```ts
class User {
  name = "Alice";

  logName = () => {
    console.log(this.name);
  };
}
```

❌ Bad:

```ts
class User {
  name = "Alice";

  logName() {
    console.log(this.name);
  }
}

const user = new User();

setTimeout(user.logName, 1000); // `this` lost
```

---

## JSDoc / TSDoc for Utility Functions

```ts
/**

  

* Adds two numbers together.

  

* @param  a - First number

  

* @param  b - Second number

  

* @returns Sum of `a` and `b`

  

*/

function add(a: number, b: number): number {
  return a + b;
}
```

---

## No Magic Strings/Numbers

❌ Bad:

```ts

if  (role  ===  "admin")  {  ...  }

```

✅ Good:

```ts

const  ROLE_ADMIN  =  "admin";

if  (role  ===  ROLE_ADMIN)  {  ...  }

```

---

## Unit tests

- Tests should cover all the paths of the functionality of a feature.

- Code coverage should be >=80%.

- Tests should run in the pipeline to ensure that the functionality is as it should be.

---

## 📖 Documentation with Storybook

- Every **component must have a Storybook entry**.

- Stories should demonstrate:

- Default usage

- Edge cases

- Theming/variations

- Use **CSF (Component Story Format)**.

```ts
import type { Meta, StoryObj } from "@storybook/react";

import { Button } from "./Button";

const meta: Meta<typeof Button> = {
  title: "Components/Button",

  component: Button,
};

export default meta;

export const Primary: StoryObj<typeof Button> = {
  args: { label: "Click Me" },
};
```

---

## React + TypeScript

[Back to top](#development-guide)

# React 18 & 19 — Team Best Practices & Patterns (Markdown)

## Project structure (root `src/`)

Keep `src/` at the repository root. Inside `src/`:

```



src/



├─ components/



│ ├─ layouts/



│ ├─ reusables/



│ ├─ User/



│ │ ├─ UserCard.tsx



│ │ ├─ UserCard.test.tsx



│ │ └─ UserCard.styles.ts



│ └─ UserList/



│ ├─ UserList.tsx



│ └─ index.ts



├─ pages/



├─ services/



├─ hooks/



├─ utils/



├─ store/



├─ models/



├─ locales/



├─ assets/



├─ __tests__/



├─ __mocks__/



└─ index.tsx





```

## **Bad component organisation example**

```



FeatureX/

└── components/

└── UserFeature/

└── UserSubFeature/

└── components/

└── UserForm/

└── UserField/

└── components/

└── UserList/

└── components/

└── UserCardView.tsx

└── UserDeleteButton.tsx

└── UserNotCardView.tsx

└── UserUpload.tsx

└── UserUploadFileList.tsx

```

---

## What’s wrong with this generic structure?

- **Too many nested levels** (`FeatureX → components → UserFeature → UserSubFeature → components → UserForm → UserField → components → UserList → components`).

- **Redundant `components/` folders** everywhere — each level repeats the same pattern

- **Poor discoverability** — to reach `UserDeleteButton.tsx` you must drill down 7 folders.

- **Not feature-based** — instead of grouping by feature (`User`), it groups by arbitrary nesting.

---

Notes:

- **components/** contains feature folders (e.g., `User/`, `UserList/`) and two subfolders at the top-level: `layouts/` (app-level layout components) and `reusables/` (small, widely reused primitives).

- Prefer **feature-based** grouping (by domain/feature) to avoid deeply nested trees and to keep related code (components, styles, tests) co-located.

---

## Naming conventions

- Components & classes: **PascalCase** (`UserCard`, `AuthProvider`).

- Modules / variables: **camelCase** (`fetchUsers`, `authService`).

- Constants: **CAPITAL_WITH_UNDERSCORE** (`API_BASE_URL`).

- Custom hooks: `use{HookName}` (`useAuth`, `useUserSearch`).

- TanStack Query hook naming: `useGet{QueryName}`, `usePost{QueryName}`, `useDelete{QueryName}`, `useUpdate{QueryName}` (e.g., `useGetUsers`, `usePostUser`).

- Event handlers: `handle{Event}` (not `on{Event}`) — e.g. `handleSubmit`, `handleToggle`.

- Files: component file same as component: `UserList.tsx`, `UserList.test.tsx`.

- Index exports: `export * from './UserList'` in `index.ts` for convenient imports.

---

## Import grouping

Group imports at the top in this order (blank line between groups):

1.  React & npm modules (react, react-dom, third-party libs)

2.  Absolute imports (app-level aliases)

3.  Services / store / models

4.  Components (feature imports)

5.  Styles / assets

Example:

```ts
import React from "react";

import { useQuery } from "@tanstack/react-query";

import { api } from "services/api";

import { store } from "store";

import { UserCard } from "components/User/UserCard";

import { UserListProps } from "models/user";

import "./UserList.css";
```

---

## `useEffect` — best practices

- Keep effects minimal and focused.

- Always include dependency arrays. Prefer explicit dependencies rather than disabling lint rules.

- Avoid putting objects/arrays inline into dependencies — memoize them instead.

- Use cleanup functions for subscriptions/timers.

- Use `useEffect` for side-effects (subscriptions, manual DOM mutations, analytics), **not** for computing UI.

Example:

```tsx
import React, { useEffect } from "react";

function UserList() {
  useEffect(() => {
    const unsub = subscribeToUserUpdates((user) => {
      // update something in local store
    });

    return () => unsub();
  }, []); // empty: run once (component mount/unmount)
}
```

When you need to react to prop/state changes:

```tsx
useEffect(() => {
  if (!selectedUserId) return;

  fetchUserDetails(selectedUserId).then(setDetails);
}, [selectedUserId]);
```

Avoid:

- Missing dependencies (causes stale closures).

- Heavy work inside effects — move heavy computation to web workers or memoized helpers.

---

## `useState` — best practices & avoiding "state wall"

- Prefer **co-locating state** closest to where it’s used.

- Avoid many shallow states that cause multiple renders — instead use a single object state or reducer if states are related.

- Use `useReducer` for complex state transitions.

- Lift state up when multiple children need it, but avoid unnecessary lifting.

Example (bad — state wall):

```tsx
// BAD: many unrelated useState calls causing prop drilling

const [filter, setFilter] = useState("");

const [page, setPage] = useState(1);

const [selected, setSelected] = useState<User | null>(null);
```

Better (grouped or reducer):

```tsx
type ListState = { filter: string; page: number; selected: User | null };

const [state, setState] = useState<ListState>({
  filter: "",

  page: 1,

  selected: null,
});

setState((prev) => ({ ...prev, page: prev.page + 1 }));
```

Or with `useReducer`:

```tsx
function listReducer(state, action) {
  switch (action.type) {
    case "setFilter":
      return { ...state, filter: action.payload, page: 1 };

    case "select":
      return { ...state, selected: action.payload };

    default:
      return state;
  }
}

const [state, dispatch] = useReducer(listReducer, {
  filter: "",

  page: 1,

  selected: null,
});
```

---

## Creating reusable hooks — patterns & best practices

- Hooks should start with `use`.

- Keep them small and single-responsibility (data fetching, local UI state, forms).

- Return a consistent API (e.g., `{ data, error, isLoading, refetch }`).

- Avoid coupling hooks to a UI; allow injection of dependencies (e.g., `api`).

- Document expected parameters and return shape with JSDoc/TS types.

Example: `useUsers.ts`

```ts
import { useQuery } from "@tanstack/react-query";

export function useGetUsers() {
  return useQuery(["users"], () => fetch("/api/users").then((r) => r.json()));
}
```

Custom state hook example:

```ts
export function useToggle(initial = false) {
  const [on, setOn] = useState(initial);

  const toggle = useCallback(() => setOn((v) => !v), []);

  return { on, toggle, setOn };
}
```

---

## `useMemo`, `useCallback`, `memo` — optimization & gotchas

- `useMemo` caches _values_; use when expensive compute depends on deps.

- `useCallback` caches _functions_; helpful when passing callbacks to memoized children to avoid re-renders.

- `React.memo` wraps components to avoid re-renders when props are shallow-equal.

Common gotchas:

- Don’t overuse — memoization has memory & CPU cost; only use when there's measurable benefit.

- `useCallback` does not prevent closures from capturing stale variables unless deps are correct.

- Avoid returning new objects inline (create them with `useMemo`).

Example with `UserList`:

```tsx



const  filtered  =  useMemo(()  =>  users.filter(u  =>  u.active),  [users]);





const  handleSelect  =  useCallback((id:  string)  =>  {



setSelectedId(id);



},  []);





// Child



const  UserCard  =  React.memo(({  user,  onSelect  })  =>  {  ...  });





```

---

## Other performance tips

- Avoid unnecessary state updates (compare before setting).

- Avoid inline style objects in JSX — they create new objects every render.

- Bad: `<div style={{ marginTop: 8 }} />`

- Better: `const style = useMemo(() => ({ marginTop: 8 }), []);`

- Avoid inline function calls in render — store handlers in `const`.

- Use virtualization (react-window/react-virtual) for long lists.

- Keep components small (single responsibility) and lazy-load less used parts.

- Avoid heavy logic in render — precompute with `useMemo`.

---

## Suspense, fallback & ErrorBoundary

- Use `React.Suspense` for lazy-loaded UI; show light fallback.

- Use error boundaries to catch rendering errors (class components only — still required for boundaries).

Example lazy loading `UserList`:

```tsx
const LazyUserList = React.lazy(() => import("components/UserList"));

function UsersPage() {
  return (
    <Suspense fallback={<div>Loading users…</div>}>
      <LazyUserList />
    </Suspense>
  );
}
```

Error boundary:

```tsx
class ErrorBoundary extends React.Component {
  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  render() {
    return this.state.hasError ? <div>Oops</div> : this.props.children;
  }
}
```

---

## Forms — React 18 & 19 form hooks (overview)

React 18 introduced several hooks around concurrency (`useTransition`, `useId`, `useSyncExternalStore`) that affect form UX (pending UI, id generation). React 19 added form-centric hooks to improve built-in form handling: **`useFormStatus`**, **`useActionState`**, **`useOptimistic`** and stronger transition support for async form submissions and optimistic updates. These hooks make handling pending state, errors, and optimistic updates simpler. ([React](https://react.dev/reference/react/useTransition?utm_source=chatgpt.com "useTransition - React"))

High-level:

- `useTransition` (React 18) — make non-blocking updates for pending UI. ([React](https://react.dev/reference/react/useTransition?utm_source=chatgpt.com "useTransition - React"))

- React 19 adds **useFormStatus**, **useActionState**, **useOptimistic** (commonly used for forms & optimistic UI). ([FreeCodeCamp](https://www.freecodecamp.org/news/react-19-new-hooks-explained-with-examples/?utm_source=chatgpt.com "React 19 – New Hooks Explained with Examples - freeCodeCamp"), [Saeloun Blog](https://blog.saeloun.com/2024/06/05/new-hooks-in-react-19/?utm_source=chatgpt.com "Explore new hooks coming up in React 19 - Saeloun Blog"))

---

## Example: react-hook-form + zod validation (User form)

```tsx
// UserForm.tsx

import { useForm } from "react-hook-form";

import { zodResolver } from "@hookform/resolvers/zod";

import { z } from "zod";

const userSchema = z.object({
  name: z.string().min(1),

  email: z.string().email(),
});

type FormValues = z.infer<typeof userSchema>;

export function UserForm({
  onSubmit,
}: {
  onSubmit: (data: FormValues) => void;
}) {
  const {
    register,

    handleSubmit,

    formState: { errors },
  } = useForm<FormValues>({
    resolver: zodResolver(userSchema),

    mode: "onBlur",
  });

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register("name")} placeholder="Name" />

      {errors.name && <span>{String(errors.name.message)}</span>}

      <input {...register("email")} placeholder="Email" />

      {errors.email && <span>{String(errors.email.message)}</span>}

      <button type="submit">Save</button>
    </form>
  );
}
```

This keeps render counts low (react-hook-form is uncontrolled by default) and uses `zod` for schema validation.

---

## Server-state: TanStack Query (react-query) patterns

- Use `useGetUsers` / `usePostUser` naming.

- Centralize query keys as constants.

- Use optimistic updates for immediate UI feedback (with rollback on error).

- Keep queries' staleTime and cacheTime reasonable.

Example:

```ts
// services/users.ts

export function fetchUsers() {
  return fetch("/api/users").then((r) => r.json());
}

// hooks/useGetUsers.ts

export function useGetUsers() {
  return useQuery(["users"], fetchUsers, { staleTime: 1000 * 60 });
}
```

---

## Lazy-loading components

```tsx
const UserDetails = React.lazy(() => import("./UserDetails"));

<Suspense fallback={<Loader />}>
  <UserDetails userId={id} />
</Suspense>;
```

Prefer route-level lazy loading (code-splitting) and small component bundles.

---

## Prop type safety (TS + PropTypes)

- Prefer TypeScript for compile-time safety.

- Use `PropTypes` for libraries consumed by plain JS apps.

- Example (TypeScript):

```ts



type  UserCardProps  =  {  user:  User;  onSelect:  (id:  string)  =>  void  };



export  function  UserCard({  user,  onSelect  }:  UserCardProps)  {  ...  }





```

- For mixed teams, keep `PropTypes` as runtime safety only for published components.

---

## Testing utilities, **tests** & **mocks** (Jest)

- Unit test pure functions in `__tests__`.

- Mock network / modules in `__mocks__`.

- Use `jest.fn()` to assert calls.

- Keep tests deterministic & isolated.

Example:

```ts
// __tests__/utils.test.ts

import { formatUserName } from "../utils/format";

test("formats name", () => {
  expect(formatUserName({ first: "Alice", last: "L" })).toBe("Alice L");
});
```

Mocking fetch example:

```ts
// __mocks__/fetch.ts

export default jest.fn(() =>
  Promise.resolve({ json: () => [{ id: 1, name: "A" }] })
);
```

---

## Storybook

- Use Storybook to document components and edge states (loading, error, empty).

- Keep stories small and focused: `UserCard.stories.tsx` showing default, loading, error.

- Snapshots are useful but prefer visual regression for UI drift.

---

## JSDoc / TSDoc

- Document exported functions/components with JSDoc/TSDoc for editors and autopopulated docs.

Example:

```ts



/**



* Display user summary.



* @param  props.user - the user to display



*/



export  function  UserCard(props:  UserCardProps)  {  ...  }





```

---

## SOLID principles mapped to React

- **S**ingle Responsibility — components do one thing (`UserList` shows list; `UserCard` renders a user).

- **O**pen/Closed — compose components rather than modifying internals; extend via props.

- **L**iskov Substitution — child components should be replaceable by similar ones without breaking parents.

- **I**nterface Segregation — split large prop objects into smaller focused props.

- **D**ependency Inversion — depend on abstractions (hooks/services) not concrete APIs.

---

## SOLID Principles in React (with `User` / `UserList` examples)

### 1. **Single Responsibility Principle (SRP)**

Each component should do **one thing**.

- `UserCard` → renders one user.

- `UserList` → arranges multiple `UserCard`s and handles list-level logic.

```tsx
// UserCard.tsx

import React from "react";

import type { User } from "models/user";

type Props = { user: User; onSelect: (id: string) => void };

export const UserCard: React.FC<Props> = ({ user, onSelect }) => {
  const handleSelect = () => onSelect(user.id);

  return (
    <article onClick={handleSelect} role="button" tabIndex={0}>
      <h3>{user.name}</h3>

      <p>{user.email}</p>
    </article>
  );
};
```

```tsx
// UserList.tsx

import React from "react";

import { UserCard } from "components/User/UserCard";

import type { User } from "models/user";

type Props = { users: User[]; onSelect: (id: string) => void };

export const UserList: React.FC<Props> = ({ users, onSelect }) => (
  <section>
    {users.map((u) => (
      <UserCard key={u.id} user={u} onSelect={onSelect} />
    ))}
  </section>
);
```

➡ **SRP applied**: Each component has a **single clear responsibility**.

---

### 2. **Open/Closed Principle (OCP)**

Components should be open for extension but closed for modification.

Instead of modifying `UserCard` directly, extend its behavior via **props** or **composition**.

```tsx
// ExtendedUserCard.tsx (uses composition, not modification)

import React from "react";

import { UserCard } from "./UserCard";

import type { User } from "models/user";

type Props = { user: User; onSelect: (id: string) => void };

export const ExtendedUserCard: React.FC<Props> = ({ user, onSelect }) => (
  <div className="highlight">
    <UserCard user={user} onSelect={onSelect} />

    {user.isAdmin && <span className="badge">Admin</span>}
  </div>
);
```

➡ **OCP applied**: New functionality without changing the original component.

---

### 3. **Liskov Substitution Principle (LSP)**

Derived or extended components should be replaceable without breaking parent components.

If `AdminUserCard` extends `UserCard`, it should still work inside `UserList`.

```tsx
// AdminUserCard.tsx

import React from "react";

import { UserCard } from "./UserCard";

import type { User } from "models/user";

type Props = { user: User; onSelect: (id: string) => void };

export const AdminUserCard: React.FC<Props> = ({ user, onSelect }) => (
  <UserCard user={user} onSelect={onSelect}>
    <strong> (Admin)</strong>
  </UserCard>
);
```

```tsx
// UserList.tsx still works fine

<UserList users={users} onSelect={handleSelect} />
```

➡ **LSP applied**: `AdminUserCard` can substitute `UserCard` without breaking `UserList`.

---

### 4. **Interface Segregation Principle (ISP)**

Do not force components to accept props they don’t need. Break large prop objects into smaller ones.

```tsx
// BAD ❌ — too many props

type UserCardProps = {
  user: User;

  onSelect: (id: string) => void;

  onDelete: (id: string) => void;

  onUpdate: (user: User) => void;

  showEmail: boolean;
};
```

```tsx
// GOOD ✅ — split into focused props

type UserCardProps = {
  user: User;

  onSelect: (id: string) => void;
};

type UserActionsProps = {
  onDelete: (id: string) => void;

  onUpdate: (user: User) => void;
};

export const UserCard: React.FC<UserCardProps & Partial<UserActionsProps>> = ({
  user,

  onSelect,

  onDelete,

  onUpdate,
}) => (
  <article>
    <h3>{user.name}</h3>

    {onDelete && <button onClick={() => onDelete(user.id)}>Delete</button>}

    {onUpdate && <button onClick={() => onUpdate(user)}>Update</button>}

    <button onClick={() => onSelect(user.id)}>Select</button>
  </article>
);
```

➡ **ISP applied**: Consumers only provide what they need.

---

### 5. **Dependency Inversion Principle (DIP)**

Components should depend on **abstractions** (hooks/services) rather than concrete implementations.

```tsx
// ❌ — component tightly coupled to fetch API

function UserList() {
  const [users, setUsers] = React.useState<User[]>([]);

  React.useEffect(() => {
    fetch("/api/users")
      .then((r) => r.json())

      .then(setUsers);
  }, []);

  return (
    <ul>
      {users.map((u) => (
        <li>{u.name}</li>
      ))}
    </ul>
  );
}
```

```tsx
// ✅ — depends on abstraction (custom hook)

import { useGetUsers } from "hooks/useGetUsers";

function UserList() {
  const { data: users = [], isLoading } = useGetUsers();

  if (isLoading) return <p>Loading...</p>;

  return (
    <ul>
      {users.map((u) => (
        <li key={u.id}>{u.name}</li>
      ))}
    </ul>
  );
}
```

➡ **DIP applied**: `UserList` doesn’t know how users are fetched; it just consumes `useGetUsers`.

---

## Size rules

- **No more than 200 lines of code per component** — keep components focused, split complex UIs into smaller subcomponents.

---

## Misc / Team conventions checklist

- Linting: ESLint + plugin:react-hooks (enforce deps).

- Formatting: Prettier.

- Types: Strict TypeScript mode.

- CI: tests & lint run on PRs.

- PRs: small, single-purpose, with snapshots/screenshots for visual changes.

- Docs: update Storybook & README for public components.

---

## Example mini components (UserList + UserCard)

_(kept deliberately small — each <200 LOC in practice)_

```tsx
// components/User/UserCard.tsx

import React from "react";

export type User = { id: string; name: string; email?: string };

export const UserCard: React.FC<{
  user: User;

  onSelect: (id: string) => void;
}> = React.memo(function UserCard({ user, onSelect }) {
  const handleClick = React.useCallback(
    () => onSelect(user.id),

    [onSelect, user.id]
  );

  return (
    <article role="article" onClick={handleClick}>
      <h3>{user.name}</h3>

      <p>{user.email}</p>
    </article>
  );
});
```

```tsx
// components/UserList/UserList.tsx

import React from "react";

import { useGetUsers } from "hooks/useGetUsers";

import { UserCard } from "components/User/UserCard";

export function UserList() {
  const { data: users = [], isLoading } = useGetUsers();

  if (isLoading) return <div>Loading…</div>;

  return (
    <section>
      {users.map((u) => (
        <UserCard key={u.id} user={u} onSelect={(id) => console.log(id)} />
      ))}
    </section>
  );
}
```

---

## Final notes & references

- React 18 introduced concurrency primitives such as `useTransition`, `useId`, and `useSyncExternalStore` used to improve UX and integration with SSR. ([React](https://react.dev/reference/react/useTransition?utm_source=chatgpt.com "useTransition - React"))

- React 19 focuses on better form handling and new hooks like `useFormStatus`, `useActionState`, and `useOptimistic`, plus improved transitions & form actions. These will change how you approach forms (but libraries like `react-hook-form` remain useful for complex client-side validation). ([React](https://react.dev/blog/2024/12/05/react-19?utm_source=chatgpt.com "React v19"), [FreeCodeCamp](https://www.freecodecamp.org/news/react-19-new-hooks-explained-with-examples/?utm_source=chatgpt.com "React 19 – New Hooks Explained with Examples - freeCodeCamp"), [React Hook Form](https://react-hook-form.com/?utm_source=chatgpt.com "React Hook Form - performant, flexible and extensible form library"))

## React Compound Components

[Back to top](#development-guide)

# Compound Components Pattern

## What are Compound Components?

Compound components are a React pattern where multiple components work together to form a cohesive unit. Instead of having one large component with many props, you break it down into smaller, composable pieces that share state and behavior through the Context API.

Each component has a specific purpose, but when combined, they create something more complex and flexible.

## Why Use Compound Components?

### 1. **Better API Design**

Instead of a component with dozens of props, you get a clean, intuitive API:

```typescript



// ❌ Without compound components - confusing props



<MenuItem



hasPrefixIcon={true}



prefixIcon={<UserIcon />}



hasSuffixIcon={true}



suffixIcon={<MoreIcon />}



text="Profile"



onPrefixClick={handlePrefixClick}



onTextClick={handleTextClick}



onSuffixClick={handleSuffixClick}



layout="grouped"



size="default"



/>





// ✅ With compound components - clear and flexible



<DTMenuItem.Root  layout="grouped"  size="default">



<DTMenuItem.LeftGroup>



<DTMenuItem.PrefixIcon>



<UserIcon  />



</DTMenuItem.PrefixIcon>



<DTMenuItem.Text>Profile</DTMenuItem.Text>



</DTMenuItem.LeftGroup>



<DTMenuItem.SuffixIcon>



<MoreIcon  />



</DTMenuItem.SuffixIcon>



</DTMenuItem.Root>



```

### 2. **Flexibility and Reusability**

You can mix and match components as needed:

```typescript



// Simple menu item with just text



<DTMenuItem.Root>



<DTMenuItem.Text>Simple  Item</DTMenuItem.Text>



</DTMenuItem.Root>





// Complex menu item with all features



<DTMenuItem.Root  layout="spread"  size="large">



<DTMenuItem.LeftGroup>



<DTMenuItem.PrefixIcon>



<FolderIcon  />



</DTMenuItem.PrefixIcon>



<DTMenuItem.Text>Documents</DTMenuItem.Text>



</DTMenuItem.LeftGroup>



<DTMenuItem.SuffixIcon>



<ChevronIcon  />



</DTMenuItem.SuffixIcon>



</DTMenuItem.Root>



```

### 3. **Better Developer Experience**

- Clear component hierarchy

- IntelliSense support for each sub-component

- Easier to understand what each part does

- Less prop drilling

## How DTMenuItem Works

### Component Structure

```typescript
const DTMenuItem = {
  Root, // Main container with context

  PrefixIcon, // Left-side icon

  Text, // Main text content

  SuffixIcon, // Right-side icon

  LeftGroup, // Groups left-side elements
};
```

### Context Sharing

The `Root` component creates a context that all child components can access:

```typescript
// Root component provides context

function Root({
  children,

  size,

  layout,

  onPrefixClick,

  onTextClick,

  onSuffixClick,
}) {
  const contextValue = useMemo(
    () => ({
      size,

      layout,

      onPrefixClick,

      onTextClick,

      onSuffixClick,
    }),

    [size, layout, onPrefixClick, onTextClick, onSuffixClick]
  );

  return (
    <MenuItemContext.Provider value={contextValue}>
      <RootContainer layout={layout}>{children}</RootContainer>
    </MenuItemContext.Provider>
  );
}

// Child components consume context

function Text({ children }) {
  const { size, layout, onTextClick } = useMenuItemContext();

  return (
    <TextWrapper
      $size={size}
      $layout={layout}
      $clickable={!!onTextClick}
      onClick={onTextClick}
    >
      {children}
    </TextWrapper>
  );
}
```

### Real Usage Example

```typescript
// From UserRoleMenu.tsx

<DTMenuItem.Root
  onPrefixClick={() => handleMenuItemClick(menuItem)}
  onTextClick={() => handleMenuItemClick(menuItem)}
  layout="grouped"
  size="default"
>
  <DTMenuItem.LeftGroup>
    <DTMenuItem.PrefixIcon>
      <DTDynamicRenderer
        componentMap={UserRoleMenuComponentMap}
        component={menuItem.Title}
      />
    </DTMenuItem.PrefixIcon>

    <DTMenuItem.Text>
      {getMessage(`UserRoleMenu.${menuItem.Title}`)}
    </DTMenuItem.Text>
  </DTMenuItem.LeftGroup>

  <DTMenuItem.SuffixIcon>
    <DTDynamicRenderer
      componentMap={UserRoleMenuComponentMap}
      component="MoreItems"
    />
  </DTMenuItem.SuffixIcon>
</DTMenuItem.Root>
```

## How Difficult Would It Be Without Compound Components?

### Without Compound Components - The Nightmare

If we tried to build the same functionality without compound components, we'd need:

#### 1. **Massive Props Interface**

```typescript
interface MenuItemProps {
  // Layout props

  layout?: "compact" | "spread" | "grouped";

  size?: "default" | "large";

  // Content props

  text?: string;

  prefixIcon?: React.ReactNode;

  suffixIcon?: React.ReactNode;

  // Behavior props

  onPrefixClick?: () => void;

  onTextClick?: () => void;

  onSuffixClick?: () => void;

  // Styling props

  className?: string;

  style?: React.CSSProperties;

  // Conditional rendering props

  showPrefixIcon?: boolean;

  showSuffixIcon?: boolean;

  showText?: boolean;

  // Icon-specific props

  prefixIconProps?: React.HTMLAttributes<HTMLSpanElement>;

  suffixIconProps?: React.HTMLAttributes<HTMLSpanElement>;

  textProps?: React.HTMLAttributes<HTMLSpanElement>;

  // Grouping props

  leftGroupProps?: React.HTMLAttributes<HTMLDivElement>;
}
```

#### 2. **Complex Conditional Logic**

```typescript
function MenuItem({
  layout = "compact",

  size = "default",

  text,

  prefixIcon,

  suffixIcon,

  onPrefixClick,

  onTextClick,

  onSuffixClick,

  showPrefixIcon = true,

  showSuffixIcon = true,

  showText = true,

  prefixIconProps,

  suffixIconProps,

  textProps,

  leftGroupProps,

  className,

  style,
}) {
  return (
    <RootContainer layout={layout} className={className} style={style}>
      {showPrefixIcon && prefixIcon && (
        <IconWrapper
          $clickable={!!onPrefixClick}
          onClick={onPrefixClick}
          {...prefixIconProps}
        >
          {prefixIcon}
        </IconWrapper>
      )}

      {showText && text && (
        <TextWrapper
          $size={size}
          $layout={layout}
          $clickable={!!onTextClick}
          onClick={onTextClick}
          {...textProps}
        >
          {text}
        </TextWrapper>
      )}

      {showSuffixIcon && suffixIcon && (
        <IconWrapper
          $clickable={!!onSuffixClick}
          onClick={onSuffixClick}
          {...suffixIconProps}
        >
          {suffixIcon}
        </IconWrapper>
      )}
    </RootContainer>
  );
}
```

#### 3. **Usage Becomes Confusing**

```typescript
// How would you use this? It's unclear and error-prone

<MenuItem
  text="Profile"
  prefixIcon={<UserIcon />}
  suffixIcon={<MoreIcon />}
  onPrefixClick={handlePrefixClick}
  onTextClick={handleTextClick}
  onSuffixClick={handleSuffixClick}
  layout="grouped"
  size="default"
  showPrefixIcon={true}
  showSuffixIcon={true}
  showText={true}
  prefixIconProps={{ style: { color: "blue" } }}
  suffixIconProps={{ style: { color: "red" } }}
  textProps={{ style: { fontWeight: "bold" } }}
  leftGroupProps={{ style: { gap: "8px" } }}
/>
```

#### 4. **Maintenance Nightmare**

- Adding new features requires updating the main component

- Props become harder to manage as the component grows

- Testing becomes more complex

- Documentation becomes overwhelming

- Type safety becomes difficult to maintain

### With Compound Components - Clean and Simple

```typescript
// Clear, flexible, and easy to understand

<DTMenuItem.Root layout="grouped" size="default">
  <DTMenuItem.LeftGroup>
    <DTMenuItem.PrefixIcon>
      <UserIcon />
    </DTMenuItem.PrefixIcon>

    <DTMenuItem.Text>Profile</DTMenuItem.Text>
  </DTMenuItem.LeftGroup>

  <DTMenuItem.SuffixIcon>
    <MoreIcon />
  </DTMenuItem.SuffixIcon>
</DTMenuItem.Root>
```

## Key Benefits Summary

1.  **Cleaner API** - Each component has a single responsibility

2.  **Better Flexibility** - Mix and match components as needed

3.  **Easier Maintenance** - Changes to one part don't affect others

4.  **Better Developer Experience** - Clear, intuitive component structure

5.  **Type Safety** - Each component has its own, focused interface

6.  **Reusability** - Components can be used independently or together

## When to Use Compound Components

Use compound components when you have:

- A component with multiple related sub-components

- Shared state or behavior between sub-components

- A need for flexible composition

- Complex prop interfaces that are hard to manage

- Components that work better as a cohesive unit

The compound component pattern makes your code more maintainable, flexible, and easier to understand. It's particularly powerful for building design system components that need to be both consistent and flexible.

## TanStack Query

[Back to top](#development-guide)

### Overview

````markdown
# TanStack Query Implementation Guide

## Query Key Management

### Centralized Query Keys

```typescript
// src/constants/reusableValues.ts

export const QueryKeys = Object.freeze({
  useUserProfileQuery: "UserProfile",

  useUserCollectionsListQuery: "UserCollectionsList",

  useUserMenuQuery: "UserMenu",

  useActionItemsQuery: "ActionItems",

  usePersonalFoldersQuery: "PersonalFolders",

  useContactListQuery: "ContactList",

  useAssociatedUsersQuery: "AssociatedUsers",

  useSearchContactListQuery: "SearchContactList",

  useContactTeamsQuery: "ContactTeams",

  useFavouriteFoldersQuery: "FavouriteFolders",

  useSetFolderAsPrimaryQuery: "SetFolderAsPrimary",

  useSendSelectedFoldersMutation: "SendSelectedFolders",

  usePinSelectedFolderMutation: "PinSelectedFolder",

  useRootFoldersQuery: "RootFolders",

  useContainerChildsQuery: "ContainerChilds",
});
```
````

### Query Key Patterns

```typescript
// ✅ Simple query key

queryKey: [QueryKeys.useUserProfileQuery];

// ✅ Query key with parameters

queryKey: [QueryKeys.useContactListQuery, listValues.id, listValues.Page];

// ✅ Query key with complex parameters

queryKey: [QueryKeys.useAssociatedWorkItemsQuery, recordInstruction];

// ✅ Mutation key

mutationKey: [QueryKeys.useSendSelectedFoldersMutation];
```

## Service Layer Patterns

### API Function Structure

```typescript
// src/services/AuthenticationService.ts

import { createAuthorised } from "./Interceptor";

import endpoints from "@/constants/endpoints";

const api = createAuthorised();

// ✅ Good - Separate API function from query hook

export const getUserProfile = async (): Promise<Profile> => {
  const response = await api.get<Profile>(endpoints.profilelogedIn);

  return response.data;
};

export const login = async (data: Authenticate): Promise<Profile> => {
  const transformedRequestBody = JSON.stringify(data);

  const response = await api.post<Profile>(
    endpoints.login,

    transformedRequestBody
  );

  return response.data;
};

export const changePassword = async (
  data: ChangePasswordDTO
): Promise<ResponseMessage> => {
  const transformedRequestBody = JSON.stringify(data);

  const response = await api.post(
    endpoints.changePassword,

    transformedRequestBody
  );

  return response.data;
};
```

### Complex API Functions

```typescript
// src/services/NewMessageService.ts

export const getContactList = async (
  listValues: GetListValues
): Promise<ListValuesList> => {
  const formattedString = formatString(endpoints.contactList, listValues.id);

  const response = await api.get<ListValuesList>(formattedString, {
    params: listValues,
  });

  return response.data;
};

export const getActionItems = async (container: string) => {
  const formattedString = formatString(endpoints.actionItems, container);

  const response = await api.get<ListActionsMenu>(formattedString);

  if (!response.data) {
    return [];
  }

  return {
    primaryItems: getPrimaryToolbarItems(response.data),

    secondaryItems: getMoreItems(response.data),
  };
};
```

## Query Hooks Implementation

### Basic Query Hook

```typescript
// src/services/AuthenticationService.ts

export function useUserProfileQuery(isSessionActive: boolean) {
  return useQuery({
    queryKey: [QueryKeys.useUserProfileQuery],

    queryFn: getUserProfile,

    enabled: isSessionActive,

    staleTime: globalPreferences.CacheStaleTime,

    gcTime: globalPreferences.CacheGcTime,

    retry: 1,

    refetchOnWindowFocus: true,

    refetchOnMount: true,
  });
}
```

### Conditional Query Hook

```typescript
// src/services/NewMessageService.ts

export const useSearchContactListQuery = (listValues: GetSearchListValues) => {
  return useQuery({
    queryKey: [
      QueryKeys.useSearchContactListQuery,
      listValues.DatasourceCode,
      listValues.Word,
    ],

    queryFn: () => searchContactList(listValues),

    enabled: !!listValues.Word && listValues.Word.length >= 2,

    select: (data) => transformContactModelResponse(data),
  });
};
```

### Query with Data Transformation

```typescript
// src/services/NewMessageService.ts

export const useContactListQuery = (listValues: GetListValues) => {
  return useQuery({
    queryKey: [QueryKeys.useContactListQuery, listValues.id, listValues.Page],

    queryFn: () => getContactList(listValues),

    enabled: false, // Manual trigger

    gcTime: 0, // No caching for search

    staleTime: 0,

    select: (data) => transformContactModelResponse(data), // Data transformation
  });
};
```

### Multiple Queries Hook

```typescript
// src/services/ActionMenuService.ts

export const useActionItemsQuery = (
  container: string,

  isSessionActive: boolean
) => {
  const containerTitle = getContainersTitle(container);

  return useQueries({
    queries: containerTitle.map((container) => ({
      queryKey: [QueryKeys.useActionItemsQuery, container],

      queryFn: () => getActionItems(container),

      enabled: isSessionActive,

      staleTime: globalPreferences.CacheStaleTime,

      gcTime: globalPreferences.CacheGcTime,

      retry: 1,

      refetchOnWindowFocus: true,

      refetchOnMount: true,
    })),
  });
};
```

## Mutation Hooks Implementation

### Basic Mutation Hook

```typescript
// src/services/AuthenticationService.ts

export const useLogin = (
  setProfile?: (profile: Profile) => void,

  setUserCollectionList?: (userCollectionList: UserCollectionList) => void,

  setIsSessionActive?: (isSessionActive: boolean) => void,

  setShowReloginModal?: (showReloginModal: boolean) => void
) => {
  const navigate = useNavigate();

  return useMutation({
    mutationFn: (data: Authenticate) => login(data),

    onSuccess: async (data) => {
      if (setProfile) {
        setProfile(data);

        setSessionStorage("ActiveSession", { timestamp: Date.now() });

        localStorage.setItem(
          "auth-event",

          JSON.stringify({
            type: "login",

            timestamp: Date.now(),
          })
        );
      }

      if (setUserCollectionList) {
        const userCollectionList = await getUserCollectionsList(data.Id);

        setUserCollectionList!(userCollectionList);
      }

      if (setIsSessionActive) {
        setIsSessionActive(true);
      }

      if (setShowReloginModal) {
        setShowReloginModal(false);
      }

      navigate(paths.home);
    },
  });
};
```

### Mutation with Cache Invalidation

```typescript
// src/services/ActionMenuService.ts

export const useCreatePersonalFolderQuery = () => {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (createPersonalFolderData: CreatePersonalFolder) =>
      createPersonalFolder(createPersonalFolderData.Name),

    onSuccess: () => {
      queryClient.invalidateQueries({
        queryKey: [QueryKeys.usePersonalFoldersQuery],
      });
    },
  });
};
```

### Mutation with Callbacks

```typescript
// src/services/NewMessageService.ts

export const useSendSelectedFoldersMutation = (
  onSuccess?: (data: SendSelectedFoldersResponse) => void,

  onError?: (error: any) => void
) => {
  return useMutation({
    mutationKey: [QueryKeys.useSendSelectedFoldersMutation],

    mutationFn: sendSelectedFolders,

    onSuccess: (data) => {
      if (onSuccess) {
        onSuccess(data);
      }
    },

    onError: (error) => {
      if (onError) {
        onError(error);
      }
    },
  });
};
```

## Component Integration

### Basic Query Usage

```typescript
// src/components/NewMessage/index.tsx

export default function NewMessage() {
  const { formatMessage } = useLocale();

  const getMessage = (id: LocaleId) => formatMessage({ id });

  // Query with loading and error states

  const {
    data: contactListData,

    refetch: refetchContactList,

    isLoading: isContactListLoading,
  } = useContactListQuery({
    id: globalPreferences.UsersDataSourceCode,

    DataSourceCode: globalPreferences.UsersDataSourceCode,

    ClassificationCode: defaultClassificationCode!,

    Page: DEFAULT_PAGE,

    PageSize: CONTACT_LIST_PAGE_SIZE,

    RootOnly: true,

    Code: DEFAULT_CODE,

    IncludePrevious: false,

    Mode: DEFAULT_MODE,
  });

  const {
    data: associatedUsers,

    refetch: refetchAssociatedUsers,

    isLoading: isAssociatedUsersLoading,
  } = useAssociatedUsersQuery(internalListCode, contactId, {
    id: globalPreferences.UsersDataSourceCode,

    DataSourceCode: globalPreferences.UsersDataSourceCode,

    ClassificationCode: defaultClassificationCode!,

    Page: DEFAULT_PAGE,

    PageSize: ASSOCIATED_USERS_PAGE_SIZE,

    RootOnly: true,

    Code: DEFAULT_CODE,

    IncludePrevious: false,

    Mode: DEFAULT_MODE,
  });

  // Handle loading states

  if (isContactListLoading || isAssociatedUsersLoading) {
    return <LoadingSpinner />;
  }

  return <div>{/* Component JSX */}</div>;
}
```

### Mutation Usage in Components

```typescript
// src/components/FileUploader/FavouriteFolders.tsx

export default function FavouriteFolders() {
  const { formatMessage } = useLocale();

  const getMessage = (id: LocaleId) => formatMessage({ id });

  // Query for data

  const {
    data: favouriteFolders,

    isLoading,

    isError,
  } = useFavouriteFoldersQuery();

  // Mutation with success/error callbacks

  const {
    mutate: sendSelectedFolders,

    isPending: isSending,

    data: selectedFoldersData,
  } = useSendSelectedFoldersMutation(
    (data) => {
      const transformedData = data?.Items?.map((item) => ({
        id: item.FolderCode,

        name: item.FolderName,

        number: item.FolderNumber,

        isPrimary: item.IsPrimary,
      }));

      for (const folder of transformedData) {
        addFolder(folder);
      }
    },

    (error) => {
      console.error("Failed to send selected folders:", error);
    }
  );

  const handleSendSelectedFolders = () => {
    const folderPayload = storedFolders.map((folder) => ({
      FolderCode: folder.id,

      FolderName: folder.name,

      FolderNumber: folder.number,
    }));

    sendSelectedFolders(folderPayload);
  };

  if (isLoading) {
    return <LoadingSpinner />;
  }

  if (isError) {
    return <div>Error loading folders</div>;
  }

  return (
    <div>
      <Button
        onClick={handleSendSelectedFolders}
        loading={isSending}
        disabled={storedFolders.length === 0}
      >
        Send Selected Folders
      </Button>
    </div>
  );
}
```

## Error Handling

### Global Error Handling

```typescript
// src/services/Interceptor.ts

const createAuthorised = (): AxiosInstance => {
  const api = axios.create({
    baseURL: import.meta.env.VITE_API_URL,

    headers: {
      "Content-Type": "application/json",
    },

    withCredentials: true,
  });

  api.interceptors.response.use(
    (response) => {
      const result = response.data.Result || response.data;

      const error = getErrorMessage(result as ResponseMessage);

      if (error) {
        createErrorModal(error?.Message);

        return response;
      }

      return response;
    },

    (error: any) => {
      createErrorModal(
        error.response.data.ResponseStatus.Message ||
          error.response.data.Message
      );

      return Promise.reject(error);
    }
  );

  return api;
};
```

### Query Error Handling

```typescript
// In components

const UserProfile = () => {
  const {
    data: profile,

    error,

    isLoading,

    refetch,
  } = useUserProfileQuery(isSessionActive);

  if (error) {
    return (
      <div>
        <p>Failed to load profile: {error.message}</p>

        <button onClick={() => refetch()}>Retry</button>
      </div>
    );
  }

  if (isLoading) {
    return <LoadingSpinner />;
  }

  return <div>{profile?.name}</div>;
};
```

### Mutation Error Handling

```typescript
// Mutation with error handling

const useCreatePersonalFolder = () => {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: createPersonalFolder,

    onSuccess: () => {
      queryClient.invalidateQueries({
        queryKey: [QueryKeys.usePersonalFoldersQuery],
      });
    },

    onError: (error) => {
      console.error("Failed to create folder:", error);

      // Error is already handled by the interceptor
    },
  });
};
```

## Lifecycle Methods

### Query Lifecycle

```typescript
export function useUserProfileQuery(isSessionActive: boolean) {
  return useQuery({
    queryKey: [QueryKeys.useUserProfileQuery],

    queryFn: getUserProfile,

    enabled: isSessionActive,

    staleTime: globalPreferences.CacheStaleTime, // 5 minutes

    gcTime: globalPreferences.CacheGcTime, // 10 minutes

    retry: 1,

    refetchOnWindowFocus: true,

    refetchOnMount: true,

    // Additional lifecycle options

    refetchOnReconnect: true,

    refetchInterval: false,

    refetchIntervalInBackground: false,
  });
}
```

### Mutation Lifecycle

```typescript
export const useLogin = (callbacks: LoginCallbacks) => {
  return useMutation({
    mutationFn: login,

    onMutate: async (variables) => {
      // Called before mutation is executed

      console.log("Starting login process...");
    },

    onSuccess: async (data, variables, context) => {
      // Called on successful mutation

      console.log("Login successful:", data);
    },

    onError: (error, variables, context) => {
      // Called on mutation error

      console.error("Login failed:", error);
    },

    onSettled: (data, error, variables, context) => {
      // Called after mutation completes (success or error)

      console.log("Login process completed");
    },
  });
};
```

### Manual Query Control

```typescript
// Manual refetch

const { refetch } = useContactListQuery(listValues);

const handleRefresh = () => {
  refetch();
};

// Manual invalidation

const queryClient = useQueryClient();

const handleInvalidate = () => {
  queryClient.invalidateQueries({
    queryKey: [QueryKeys.useContactListQuery],
  });
};

// Manual cache update

const handleUpdateCache = (newData: ContactList) => {
  queryClient.setQueryData(
    [QueryKeys.useContactListQuery, listValues.id, listValues.Page],

    newData
  );
};
```

## Performance Optimization

### Query Configuration

```typescript
// Global preferences

export const globalPreferences = {
  CacheStaleTime: 5 * 60 * 1000, // 5 minutes

  CacheGcTime: 10 * 60 * 1000, // 10 minutes

  CheckSessionInterval: 5000, // 5 seconds
} as const;

// Query with optimized settings

export function useUserProfileQuery(isSessionActive: boolean) {
  return useQuery({
    queryKey: [QueryKeys.useUserProfileQuery],

    queryFn: getUserProfile,

    enabled: isSessionActive,

    staleTime: globalPreferences.CacheStaleTime,

    gcTime: globalPreferences.CacheGcTime,

    retry: 1,

    refetchOnWindowFocus: true,

    refetchOnMount: true,
  });
}
```

### Data Transformation

```typescript
// Transform data in query

export const useContactListQuery = (listValues: GetListValues) => {
  return useQuery({
    queryKey: [QueryKeys.useContactListQuery, listValues.id, listValues.Page],

    queryFn: () => getContactList(listValues),

    enabled: false,

    select: (data) => transformContactModelResponse(data), // Transform data
  });
};

// Transform function

export const transformContactModelResponse = (data: ListValuesList) => {
  return data.Items.map((item) => ({
    id: item.Id,

    name: item.Name,

    email: item.Email,

    // ... other transformations
  }));
};
```

### Cache Management

```typescript
// Invalidate specific queries

const queryClient = useQueryClient();

const handleUserUpdate = () => {
  queryClient.invalidateQueries({
    queryKey: [QueryKeys.useUserProfileQuery],
  });
};

// Invalidate multiple related queries

const handleUserDataUpdate = () => {
  queryClient.invalidateQueries({
    queryKey: [QueryKeys.useUserProfileQuery],
  });

  queryClient.invalidateQueries({
    queryKey: [QueryKeys.useUserCollectionsListQuery],
  });
};

// Remove queries from cache

const handleClearCache = () => {
  queryClient.removeQueries({
    queryKey: [QueryKeys.useContactListQuery],
  });
};
```

## Best Practices Summary

1.  **Always use centralized QueryKeys** from constants

2.  **Separate API functions from query hooks** for better testability

3.  **Use proper error handling** with global interceptors

4.  **Implement data transformation** using the `select` option

5.  **Use conditional queries** with the `enabled` option

6.  **Handle loading and error states** in components

7.  **Use mutations for data modifications** with proper cache invalidation

8.  **Optimize query configuration** with appropriate staleTime and gcTime

9.  **Use lifecycle methods** for complex state management

10. **Implement proper TypeScript typing** for all query and mutation functions

---
