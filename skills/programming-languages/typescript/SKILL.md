# TypeScript Skill

## Test Runner

```
npx jest
```

## BDD Framework

`jest-cucumber` — Gherkin scenarios parsed and run inside Jest

## File Naming Conventions

| Artifact | Pattern |
|---|---|
| Unit test | `*.test.ts` |
| Integration test | `*.integration.test.ts` |
| BDD feature file | `*.feature` |
| Step definitions | `*.steps.ts` |

## Assertion Style

```ts
expect(actual).toBe(expected)          // primitive equality
expect(actual).toEqual(expected)       // deep equality
expect(actual).toBeTruthy()
expect(actual).rejects.toThrow()
```

## Mocking

```ts
jest.mock('../path/to/module')
jest.fn()
jest.spyOn(object, 'method')
```

## context7 Library IDs

| Library | context7 ID | Notes |
|---|---|---|
| Next.js | `/vercel/next.js` | App Router, Server Actions, routing |
| React | `/facebook/react` | Components, hooks, JSX |
| Nodemailer | `/nodemailer/nodemailer` | SMTP email sending |
| Jest | `/jestjs/jest` | Test runner, assertions, mocking |
| Tailwind CSS | `/tailwindlabs/tailwindcss` | Utility-first CSS framework |
