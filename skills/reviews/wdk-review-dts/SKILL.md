---
name: wdk-review-dts
description: Review and maintain WDK .d.ts type definitions (manual updates for JavaScript modules, documented declarations, exports, internal exclusion, interface/abstract declarations, no build:types).
user-invocable: true
argument-hint: "[project types/ directory or root]"
---

# WDK .d.ts Maintenance Review

You are reviewing the `.d.ts` type definitions of a WDK module. Apply the rules below. The rules are repository-agnostic — no WDK module is a "golden reference"; apply every rule to every module equally, and if existing declarations conflict with a rule, the declaration is the candidate for change, not the rule.

Rules are **Required** or **Style**.

- **Required:** TD1, TD2, TD3, TD4, TD5, TD6 (declarations reachable through the package's `exports`), TD7, TD8, TD9. Report each violation with:
  1. **Rule violated** (e.g., TD1)
  2. **File and line**
  3. **What goes wrong**: the effect on a caller, on a maintainer reading the docs or types, or on test reliability
  4. **Suggested fix** with corrected code
- **Style:** TD6 for declaration files nothing exports. Report only one line per rule with its count, unless the user asks for the list. Style findings never fail a review.

Report a finding only if you can state what goes wrong. Mark each Required finding **critical** (callers break, or funds or a transaction can be lost), **major** (a contract or guide requirement isn't met, including extra fees), or **minor** (documentation, test quality, or hygiene). Count a finding once per rule and failure mode, with the number of sites in parentheses, and list the sites. A finding already reported under another skill or a `wdk-review-module` M item is reported once; the others say "same cause as …". If the only effect is that the code differs from the rule's wording, it is not a finding.

Group findings by file. After all files are reviewed, give the count of Required findings per rule, then the Style counts.

---

## Type Definition Conventions

### TD1. JavaScript modules: update `.d.ts` files by hand — never run `npm run build:types`

In a JavaScript module (JSDoc-typed `.js` source), after changing public JSDoc, **do not** run `npm run build:types` (`tsc`), or any script that regenerates `types/`, while writing or reviewing code. Hand-edit the affected `.d.ts` files, touching only the declarations that changed, and commit them with the source, so every change to the shipped types is reviewed in the same PR. `build:types` rewrites unrelated declarations.

A JavaScript module whose `prepack`, release workflow, or other publish step regenerates `types/` ships declarations nobody reviewed: flag it (major).

In a TypeScript module, `tsc` emits the declarations from the reviewed `.ts` source during the build; that is expected. The emitted declarations keep their documentation (`removeComments` is off, so every public declaration carries its doc comment), and nobody edits them by hand after the build. Review the doc comments in the `.ts` source with the same rules as JSDoc. A TypeScript module whose published declarations lose their doc comments fails (major).

---

### TD2. Update `types/index.d.ts` when adding new public types

Every new `@typedef` that's part of the public API must appear in `types/index.d.ts`. Add the corresponding declaration by hand in a JavaScript module; in a TypeScript module, export the type from the source.

---

### TD3. Export the whole public API from `index.js`

Every component of the module's public API must be exported from `index.js`, so consumers can import it from the module alone. Public and protected members are part of the public API, and so is every component their definitions reference, transitively. If a public method takes an argument of type `X`, `X` is part of the public API. If `X` has a property of type `Y`, `Y` is too, and so on. The same holds for return types, the errors in `@throws`, super-classes and parent-module types, and any other component a definition references.

```javascript
// index.js
export { default as WalletAccountBtc } from './src/wallet-account-btc.js'
/** @typedef {import('./src/wallet-account-btc.js').GetBalanceResult} GetBalanceResult */
```

---

### TD4. Re-export parent module types from child modules

When a module extends another WDK module's public types, re-export those types from the extending module's `index.js` so consumers don't need a direct dependency on the parent.

---

### TD5. Export every error the public API declares from both `index.js` and `types/`

Every error class declared in the `@throws` tags of the module's public API must be exported from `index.js` and have a corresponding declaration in `types/`. This includes the module's own error classes and the errors it throws from `@tetherto/wdk-wallet` or the WDK packages it builds on (e.g., `@tetherto/wdk-wallet-evm`), which are re-exported. Consumers need to catch and type-check errors, and should be able to import every name from the module alone, without a direct dependency on those packages.

---

### TD6. Exclude internal types from `types/` folder

Types for internal modules — modules that aren't part of the public API, such as those prefixed with `_` or inside `src/internal/` — must not appear in the public `types/` folder. Flag only declarations that a caller can reach through the package's `exports`; a declaration file nothing exports is dead weight, not a leak, so count it under Style. Mark them `@internal` in JSDoc and never write declarations for them. In a TypeScript module, set `stripInternal` or keep internal files out of the exported declaration paths.

A component that the public API references is part of the public API, so it can't be internal. If a public or protected definition references an internal component, flag it: either make the component public (move it out of `src/internal/`, drop its `_` prefix), document it, and export it, or stop referencing it from the public API.

---

### TD7. Interfaces use `interface` in `.d.ts`

JSDoc `@interface` classes must be declared as `interface` (not `class`) in `.d.ts`.

```typescript
export class IElectrumClient { ... }            // wrong
export interface IElectrumClient { ... }        // correct
```

An `@interface` that is a runtime class extending a WDK interface that `@tetherto/wdk-wallet` itself declares as a `class`, such as `ISigner` or `IDisposable`, may be declared as `class`.

---

### TD8. Abstract classes use `abstract class` in `.d.ts`

JSDoc `@abstract` classes must be declared as `abstract class` in `.d.ts`.

---

### TD9. Declarations match the code

Every declaration in `types/` (in a TypeScript module, the `tsc` declaration output) matches the current source: no member, type or alias the source has removed or changed, and nothing the source adds left out. In a JavaScript module, update the affected `.d.ts` files by hand with each change to JSDoc or type annotations, review follow-ups included. In a TypeScript module, the build emits them from the source. A stale declaration gives callers wrong types and can hide a conflict with a subclass.

---

## Review Workflow

1. **Declarations match the code** — every published declaration matches the current source and keeps its documentation. JavaScript modules: edited by hand and committed with the source; `npm run build:types` is never run, and no publish step regenerates `types/`. TypeScript modules: emitted by `tsc` from the source with comments kept (Required).
2. **Public API exported** — every new public `@typedef` appears in `types/index.d.ts`; every component of the public API, including every component its definitions reference transitively, is exported from `index.js`; parent-module types are re-exported from child modules; and every error class declared in the `@throws` of the public API, own or from another WDK package, is exported from both `index.js` and `types/`.
3. **Internal types excluded** — types for internal modules (not part of the public API, e.g., prefixed with `_` or inside `src/internal/`) must never appear in the public `types/` folder where a caller can reach them through `exports` (unreachable declaration files count under Style); mark them `@internal` and never write declarations for them; no public or protected definition references an internal component.
4. **Interface / abstract declarations** — confirm `@interface` classes are declared as `interface` (not `class`, unless the runtime class extends a WDK interface that `@tetherto/wdk-wallet` declares as `class`) and `@abstract` classes as `abstract class` in the `.d.ts`.
5. **Diff and audit** — diff the `types/` folder against its previous state (TypeScript: diff the `tsc` declaration output of the base and head builds) and review every edit for correctness; treat every removed declaration as a possible public-API regression until you have confirmed the removal is intentional.
