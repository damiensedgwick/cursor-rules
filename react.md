# React Rules

**Description:** Best practices and conventions for React development, focusing on modern functional components, hooks, and performance optimization. These rules ensure maintainable, scalable React applications.

**Globs:** `**/*.{jsx,tsx,js,ts}`

**Always Apply:** false

1. Use functional components with Hooks instead of class components.
2. Keep components small, focused, and reusable.
3. Pass data via props; avoid prop drilling by using context or state libraries.
4. Use `useState` and `useReducer` for local state, `useEffect` for side effects.
5. Prefer CSS Modules, Styled Components, or Tailwind over global CSS.
6. Extract reusable UI into separate components.
7. Use keys (`key` prop) when rendering lists to maintain state consistency.
8. Avoid unnecessary re-renders with `React.memo` where beneficial.
9. Keep JSX clean — avoid deeply nested markup when possible.
10. Use TypeScript for better type safety and developer experience.
11. Implement proper error boundaries for error handling.
12. Use React DevTools for debugging and performance analysis.
13. Prefer composition over inheritance for component reuse.
14. Use React.lazy and Suspense for code splitting.
15. Follow the single responsibility principle for each component.
