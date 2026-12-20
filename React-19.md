# React Roadmap (Basic to Advanced) — React 19 (with Interview Questions)

## 🟢 1. Fundamentals
- What is React & SPA
- Virtual DOM vs Real DOM
- JSX
- Components
- Props
- State

### Interview Questions
- What problem does React solve?
- Difference between Virtual DOM and Real DOM?
    The **Real DOM** is the browser's representation of the UI. Direct updates are slow because they trigger expensive layout calculations and repaints (reflows).

    ```javascript
    // Manual DOM manipulation (Costly for frequent updates)
    document.getElementById("title").innerText = "Hello";
    ```

    The **Virtual DOM (VDOM)** is a lightweight, in-memory representation of the Real DOM. React uses it to optimize updates via **Reconciliation**.

    **How it works:**
    1. **Snapshot**: React creates a new VDOM tree whenever state or props change.
    2. **Diffing**: It compares the new tree with the previous snapshot to identify changes.
    3. **Patching**: React applies only the minimal necessary updates to the Real DOM in a batch.


    > ![virtual-dom-steps](./images/virtual-dom-steps.png)

- How JSX gets converted under the hood?
- Props vs State?
- Functional vs Class components?

---

## 🟡 2. Core Hooks
- useState
- useEffect
- useRef
- useMemo
- useCallback
- React.memo

### Interview Questions
- Difference between useEffect and useLayoutEffect?
- When should you NOT use useMemo/useCallback?
- How does useRef avoid re-renders?
- Explain dependency array in useEffect?
- What causes infinite loops in useEffect?

---

## 🟠 3. Component Design & Patterns
- Lifting state
- Composition
- Reusable components
- Compound components

### Interview Questions
- How do you avoid prop drilling?
- Composition vs inheritance?
- How would you design a reusable modal component?
- What are compound components?

---

## 🔵 4. State Management
- Context API
- useReducer
- Redux Toolkit
- Zustand

### Interview Questions
- Context vs Redux?
- When to use global state?
- How does useReducer differ from useState?
- How do you prevent unnecessary re-renders with Context?

---

## 🟣 5. Performance Optimization
- Memoization
- Code splitting
- Lazy loading

### Interview Questions
- Why do unnecessary re-renders happen?
- Difference between useMemo and useCallback?
- When does React.memo fail?
- How would you optimize a slow component?

---

## 🔴 6. Advanced Hooks & Internals
- Custom hooks
- Hook rules
- Closures
- Stale state

### Interview Questions
- Why hooks must be called at top level?
- What is stale closure problem?
- How do custom hooks share logic?
- Explain how hooks work internally?

---

## ⚫ 7. React 18 / 19 Features

### Interview Questions
- What is concurrent rendering?
- What is useTransition?
- What is the use() hook?
- What are Server Actions?
- Difference between blocking and non-blocking UI?

---

## 🟤 8. Data Fetching
- React Query
- SWR
- Caching
- Optimistic updates

### Interview Questions
- Why not fetch inside useEffect always?
- What problems does React Query solve?
- What is caching strategy?
- What are optimistic updates?

---

## 🟢 9. Routing
- React Router

### Interview Questions
- Difference between BrowserRouter and HashRouter?
- What are protected routes?
- How does lazy loading work in routing?

---

## 🟡 10. Forms
- React Hook Form
- Validation

### Interview Questions
- Controlled vs uncontrolled?
- Why React Hook Form is performant?
- How do you handle large forms?
- How to validate forms efficiently?

---

## 🟠 11. Testing
- Jest
- React Testing Library

### Interview Questions
- Unit vs integration testing?
- What should you test in React?
- How do you mock API calls?

---

## 🔵 12. Architecture
- Folder structure
- Feature-based design

### Interview Questions
- How do you structure large apps?
- What is atomic design?
- How do you separate concerns?

---

## 🟣 13. SSR / SSG / RSC

### Interview Questions
- CSR vs SSR vs SSG?
- What is hydration?
- What are React Server Components?
- Benefits of SSR?

---

## 🔴 14. Security
- XSS
- Sanitization

### Interview Questions
- How to prevent XSS in React?
- What is dangerouslySetInnerHTML?
- How to secure APIs?

---

## ⚫ 15. Real-world Skills

### Interview Questions
- How do you debug re-renders?
- How do you optimize large dashboards?
- How do you handle edge cases?
- Example of a performance issue you fixed?
