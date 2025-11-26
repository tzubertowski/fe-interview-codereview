# Code Review Cheatsheet

This document lists all intentional code smells for the interviewer's reference.

---

## package.json Issues

| Issue | Location | What's Wrong |
|-------|----------|--------------|
| Wildcard version | `"vue": "*"` | Accepts any version, breaks reproducibility |
| Too broad range | `"axios": ">=0.1.0"` | Accepts breaking changes |
| Multiple majors | `"lodash": "^3 \|\| ^4"` | Inconsistent behavior possible |
| Latest tag | `"moment": "latest"` | Non-deterministic builds |
| Unsafe dev deps | `"vite": "*"` | Same issues in dev tooling |
| Unused dependencies | axios, lodash | Bloats bundle, never used |
| Deprecated package | moment | Should use date-fns or dayjs |

---

## Vue-Specific Issues

### App.vue

| Issue | Line(s) | What's Wrong | Fix |
|-------|---------|--------------|-----|
| `:key="index"` | 17-18 | Using array index as key causes rendering bugs on reorder/delete | Use unique `item.id` |
| `$forceUpdate()` | 87 | Anti-pattern, indicates reactivity misunderstanding | Remove, Vue handles reactivity |
| `this.$refs` in mounted | 165 | Works but fragile, ref might not exist | Add null check or use `$nextTick` |
| No `beforeUnmount` cleanup | - | Timer (`setInterval`) never cleared | Add `beforeUnmount` hook to clear timer |
| Event listener not removed | 168 | Memory leak, `beforeunload` listener persists | Remove in `beforeUnmount` |
| Method in template | 27-28 | `getCompletedCount()` and `calculateAverageProgress()` called on every render | Make these computed properties |
| `var self = this` | 150 | Old pattern to preserve context | Use arrow function |
| Inline styles | 32 | `style="background: red"` in template | Use CSS class |

### goalItem.vue

| Issue | Line(s) | What's Wrong | Fix |
|-------|---------|--------------|-----|
| `this.$parent` | 55, 66 | Tight coupling, breaks if parent changes | Emit event instead |
| Direct prop mutation | 99 | `this.goal.title = e.target.value` mutates prop | Emit update event |
| `document.querySelector` | 94 | DOM manipulation in Vue, fragile | Use `ref` |
| Global event listener | 109-114 | Memory leak, never removed | Store ref and remove in `beforeUnmount` |
| Watch without deep | 103-106 | Watching object but not deep, won't catch nested changes | Add `deep: true` or watch specific property |

### progress-bar.vue

| Issue | Line(s) | What's Wrong | Fix |
|-------|---------|--------------|-----|
| Bad prop names | `a`, `b` | Meaningless names | Use `current`, `max` or `value`, `total` |
| Method for computed value | `calcWidth()` | Called in template, should be computed | Make computed property |
| No prop validation | props | Just `['a', 'b']` array syntax | Use object syntax with type, required, validator |

---

## JavaScript Issues

| Issue | Location | What's Wrong | Fix |
|-------|----------|--------------|-----|
| `var` keyword | Throughout | Function-scoped, hoisting issues | Use `const`/`let` |
| `==` instead of `===` | Multiple | Type coercion bugs | Use strict equality |
| For loops | Throughout | Verbose, error-prone | Use `.filter()`, `.find()`, `.map()`, `.reduce()` |
| Single-letter variables | `t`, `tp`, `c`, `g`, `v`, `x` | Unreadable | Use descriptive names |
| `alert()` | App.vue:70 | Blocking, bad UX | Use toast/notification component |
| `console.log` | App.vue:148 | Left in production code | Remove or use proper logging |
| No error handling | localStorage calls | Could throw in private browsing | Wrap in try/catch |

---

## Naming Convention Issues

| Issue | Examples |
|-------|----------|
| Inconsistent file naming | `goalItem.vue` (camelCase) vs `progress-bar.vue` (kebab-case) |
| Inconsistent data naming | `Title` (PascalCase) vs `type` (camelCase) |
| Inconsistent CSS classes | `goal_header` (snake_case) vs `goalType` (camelCase) |
| Inconsistent method naming | `AddGoal` (PascalCase) vs `updateGoal` (camelCase) vs `DeleteGoal` (PascalCase) |

---

## Structural Issues

| Issue | What's Wrong | Fix |
|-------|--------------|-----|
| Options API | Outdated for Vue 3 | Use Composition API with `<script setup>` |
| No TypeScript | No type safety | Add TypeScript |
| No prop types | Props not validated | Add proper prop definitions |
| No emits declaration | Events not documented | Add `emits` option |
| Mixed event syntax | `v-on:click` and `@click` | Pick one (prefer `@click`) |
| No component lazy loading | All loaded upfront | Use `defineAsyncComponent` if needed |

---

## Bonus Discussion Points

1. **State Management**: For larger apps, should this use Pinia?
2. **Testing**: No tests - what would you test first?
3. **Accessibility**: Missing ARIA labels, keyboard navigation incomplete
4. **Performance**: `setInterval` for autosave vs debounced save on change
5. **Security**: `JSON.parse` without validation could throw
6. **Bundle Size**: moment.js is huge (300KB+), consider date-fns (tree-shakeable)

---

## Quick Reference: Issue Count by Severity

- **Critical** (will cause bugs): 4
  - `:key="index"`, prop mutation, missing cleanup, `$parent` coupling

- **Major** (bad practice): 8
  - `$forceUpdate`, methods in template, `var`, `==`, no prop validation, etc.

- **Minor** (style/convention): 10+
  - Naming inconsistencies, inline styles, old patterns, etc.

---

## Expected Candidate Response Time

- **Junior**: Should catch 5-10 issues in 30 mins
- **Mid-level**: Should catch 10-15 issues in 30 mins
- **Senior**: Should catch 15+ issues and suggest architectural improvements
