# 08. Frontend Depth (Maintain, Don't Expand)
 
Priority: maintain. Timeline: about 1 hour a week, ongoing.
 
## Why it matters
 
React and TypeScript are your strongest assets and make you a credible full-stack candidate. But pure UI implementation is the most commoditized layer, so the goal is to stay sharp without spending your main study hours here.
 
## What to maintain
 
### Performance
- [ ] Core Web Vitals: LCP, INP, CLS, and what causes each to be bad
- [ ] Bundle analysis, code splitting, lazy loading
- [ ] React rendering: re-render causes, memoization when it actually helps, keys, lists
- [ ] Image and font optimization, caching headers
- [ ] Measure with Lighthouse and the browser performance panel, not guesses
 
### Accessibility
- [ ] Semantic HTML first, ARIA only when needed
- [ ] Keyboard navigation and focus management
- [ ] Color contrast, labels, error messaging for forms
- [ ] Test with a screen reader at least once
 
### State and data
- [ ] Server state (TanStack Query) vs client state (Zustand): where each belongs
- [ ] Caching, invalidation, optimistic updates
- [ ] Forms and validation sharing Zod schemas with the backend
 
### Testing
- [ ] Component tests with React Testing Library (test behavior, not implementation)
- [ ] 2-3 Playwright end-to-end flows for the critical paths
 
### Interview staples
- [ ] Closures, `this`, promises and async/await, event loop (shared with Node prep)
- [ ] TypeScript: generics, utility types, narrowing, discriminated unions
- [ ] How the browser renders a page; what triggers reflow and repaint
 
## What NOT to spend time on
 
- Learning another new framework
- Pixel-polish of side projects
- Chasing every new frontend library
 
## Apply it to the project
 
- [ ] Run Lighthouse on the project and fix the top three issues; record before/after scores
- [ ] Do an accessibility pass on the main forms
- [ ] Share validation schemas between frontend and backend (one source of truth)
- [ ] Add Playwright tests for login and one core workflow
 
## Interview questions to be able to answer
 
1. Why is this component re-rendering, and how would you find out?
2. TanStack Query vs Zustand: what goes where?
3. How would you improve a slow page, step by step?
4. Explain a TypeScript generic constraint with an example.
5. How do you make a form accessible?
 
## Done when
 
You can improve a page's performance with measurements, explain your state-management choices, and your project's frontend has tests and passes a basic accessibility check.
 
