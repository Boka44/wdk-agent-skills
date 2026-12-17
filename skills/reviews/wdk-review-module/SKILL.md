---
name: wdk-review-module
description: Pre-review a WDK wallet or protocol module against the contribution guide, checking every rule and checklist item and reporting pass, fail, not run, or n/a. Use before requesting a WDK source review.
user-invocable: true
argument-hint: "[module root directory]"
---

# WDK Module Pre-Review

Review the module at the provided path (or the current project if none given) against the [contribution guide](https://docs.wdk.tether.io/tools/create-wdk-module/). Read the guide first. If this skill and the guide disagree, the guide wins. If the page has no "Pre-Review Checklist" section, say so and review against this skill alone.

## Before you start

- Run every command from the module root.
- Use the package manager the repo declares (`packageManager` in `package.json`, or its lockfile). Commands below use npm; run the equivalent, such as `pnpm test` for `npm test`, and say which you ran.
- Install dependencies from the lockfile (`npm ci`, `pnpm install --frozen-lockfile`, or `yarn install --frozen-lockfile`).
- Judge the module against the latest releases of `@tetherto/wdk-wallet` and of the host wallet packages (`npm view <package> version`), not the copies in its dev lockfile, which can be older. A finding that only an older dev copy produces is not a finding. If the M18 packed install resolves an older release than the latest, report that under M5.
- Use a `bare` at least as new as the highest `engines.bare` in the packed install, because that is what ships. In the packed install directory, `grep -rhoE --include=package.json '"bare": *">=[^"]+"' node_modules | sort -uV | tail -1` prints the highest. A `bare` in the module's `devDependencies` counts if it is new enough. Otherwise install `bare` in a scratch directory with your usual install process and use that one. An old `bare` is a reason for not run, never for fail.

## Results

Give every item one result, with its evidence (the command and outcome, or the file and line):

- **pass**: you ran the command or read the code, and it holds.
- **fail**: it does not hold. Give the smallest fix.
- **not run**: you could not check it. Say what is missing. If you checked only part of an item, give the result for that part and add "partly not run:" with what is missing.
- **n/a**: it does not apply to this module type, or the module has no such code path. Say why.

Mark each fail **critical** (callers break, funds or transactions can be lost, or the package can't be installed or run), **major** (a requirement isn't met), or **minor** (documentation or hygiene).

A tool missing from your machine is a reason for not run. A defect in the module's own files or scripts on a platform it supports, such as line endings or a script that can't start on Windows, is a fail; name the platform. A platform is supported when the README, `engines`, `os`, or the CI matrix names it; otherwise a failure that occurs only on your platform is a note, not a fail.

Code that is still a stub, a `TODO`, or returns `undefined` where the contract returns a value is a fail ("not implemented"), not a pass or n/a. When one cause fails several items, give each its result and write "same cause as Mx" instead of repeating the fix.

A claim in a README is not evidence that the code does it. Do not use real funds, real keys, or paid APIs unless the user says so. End with the count of each result, then the failures ordered by severity. Give the companion skills' Required findings (M24) the same severity scale: an extra fee is major, a wrong read result with no funds or transaction at risk is major, and only a broken caller or a lost fund or transaction is critical. This holds for M items too.

## Rules

### All modules

- **M1. Run on Bare.** `exports["."].bare` points to an entry that exists and loads `bare-wdk-runtime`, as the CLI generates. This is a static check; it doesn't run the entry.
- **M2. Resolve one copy of `@tetherto/wdk-wallet`.** `package.json` declares a version range, not an exact version. No WDK package it depends on pins `@tetherto/wdk-wallet` to an exact version. If one does, fail and name it, even when it is an official `@tetherto` package. For a protocol, the fix is to declare that package (for example `@tetherto/wdk-wallet-evm`) as a peer dependency so the host's copy is used. For a wallet built on it, name the upstream pin as the cause. For a wallet, a second copy also breaks callers' `instanceof` checks on error classes.
- **M3. Keep failures distinct.** Invalid input, unsupported operations, missing or invalid configuration (a constructor throws `ValueError` for either, even when the parent constructor declares none), missing records, and provider failures throw. They never become an empty or successful result, whether by `catch`, early return, or empty stub, except that a quote that can't simulate the transaction yet may return a marked, documented estimate when the chain rejected the simulation (a revert with revert data, or insufficient funds; a failed RPC call still throws), and a quote may skip a check that only matters at execution, such as `minAmountOut`, when its documentation says so; a missing record returns `null` only where the inherited contract says so. A list method whose filter matches nothing, including an unsupported chain or token, returns an empty list unless its contract declares an error for that case. Each error is the most specific one the method's contract allows: a WDK error that fits and is declared, or a sub-class of a declared error. When the error that fits best isn't declared, throw the closest declared one; a missing declaration is reported upstream, not worked around. Every thrown error extends `WdkError`, except external errors that can't occur by construction and are left to propagate. An override throws only the errors its super-class definition declares, or their sub-classes (`UnsupportedOperationError` only where declared); a method the module adds may throw any fitting error that extends `WdkError`. Each of these errors has `@throws`. `NotImplementedError` and `AssertionError` never appear in `@throws`.
- **M4. Never lose a transaction.** After a submission, every result and error path keeps the transaction identifier and partial-execution details. A failed submission is distinct from an unknown broadcast outcome: an error raised before the transaction is broadcast, such as a rejected signature or a failed estimate, is a failure, not an unknown outcome. A catch around the submission that reports every error it can't prove was raised before the broadcast as an unknown outcome is correct, not a blanket catch. For a protocol module that hands submission to the host account, pass when no code after the submission can throw or drop the result. A wallet module owns its broadcast: its catch keeps the identifier fixed before the broadcast (txid, signature, user-operation hash) on every error path after the broadcast call. n/a if the module adds and overrides no submission path.
- **M5. Add, don't redefine.** The module extends the base class for its type in the latest `@tetherto/wdk-wallet` release (`npm view @tetherto/wdk-wallet version`). A wallet built on another WDK wallet, such as `@tetherto/wdk-wallet-evm`, extends that package's classes instead. A variant with a different account model, such as an ERC-4337 smart account, may extend the `@tetherto/wdk-wallet` base classes and use the parent package by composition. Each override of an inherited instance method keeps the parameters, meaning, and return shape of the method it replaces, and a method that executes never ignores an execution limit the parent's definition accepts, such as `minAmountOut` or a slippage limit; constructors keep every overload of the parent, and may make `config` required when the module has required fields. A static factory on the module's own class isn't an override. The module implements every method of each interface it `@implements`, overrides every method it inherits that throws `NotImplementedError`, and never overrides one to throw it.
- **M6. Export what callers need.** `index.js` exports the whole public API, including every type that public and protected definitions reference, transitively, and re-exports the types of the parent module it extends, each with a declaration in `types/`. Every error in `@throws` is exported from `index.js` and declared in `types/`, including the errors from `@tetherto/wdk-wallet` and other WDK packages, so callers can import every name from this package alone.
- **M7. Leave secrets and logs to the host.** `grep -rnE "console\.[a-z]+\(" src index.js bare.js` finds nothing. Provider requests and telemetry are disclosed in the README.
- **M8. Honor fee caps.** A method whose contract declares `MaximumFeeExceededError` (its super-class definition, or its own `@throws` for a method the module adds) honors its fee cap, such as `transferMaxFee`, `transactionMaxFee`, `swapMaxFee`, or a cap the module adds: when a caller sets one and the costs exceed it, the method throws `MaximumFeeExceededError`, and its `@throws` says the error is thrown only when a cap is set, even when the tag is copied from the parent. The cap binds what is signed: check it against the most the signed transaction can pay (its gas limit times its maximum fee per gas, or the user operation's maximum cost), or pass it to the account so the account refuses a costlier one; a check against an estimate the account repeats at send time doesn't honor the cap. When the costs can't be evaluated against a set cap, the method throws instead of sending. A per-call option may override a configured cap when the method documents it, as `wdk-wallet-evm-erc-4337` does for `transactionMaxFee`. A method that doesn't declare `MaximumFeeExceededError` isn't required to check a cap; if it checks one, it reports a breach with an error its contract declares.

### Protocol modules

- **M9. Sign with the host's account.** Signing and submission go only through the account given to the constructor. There is no seed or private key input, and no second signer.
- **M10. Use the chain's types.** A module bound to one chain types the account and transactions with that chain module's classes (for EVM, `WalletAccountEvm` and `EvmTransaction`), not the base interfaces, and doesn't check at runtime for methods those types guarantee.
- **M11. Report status honestly.** An unrecognized status value in a successful response, including a transaction receipt, maps to `pending` for swidge and SDA, or `in_progress` for fiat. A transaction that exists but has no receipt yet is `pending`. Invalid identifiers, missing records (an unknown id or hash), and failed requests throw; a failed lookup is never reported as `pending`. n/a for swap, bridge, and lending.

### Wallet modules

- **M12. Override both account factories.** A variant that changes the account class overrides `getAccount()` and `getAccountByPath()`. Every factory, including `toReadOnlyAccount()`, returns the module's own classes.
- **M13. Clear their own state.** `dispose()` clears the module's extra keys or sessions and calls `super.dispose()`, in either order, and calling it again does nothing.

## Checklist

### Package

- **M14. Name.** `name`, with or without an `@scope/` prefix, matches what the CLI generates: `wdk-wallet-<chain>[-<variant>]`, `wdk-protocol-<swap|bridge|lending>-<name>-<chain>`, or `wdk-protocol-<fiat|swidge|sda>-<name>`. `npm view @tetherto/<name without scope> version` returns 404, because official package names are reserved, unless the module is that `@tetherto` package. If the package is already published, `npm view <name> maintainers` lists the maintainers for the user to confirm. If `package.json` has `"private": true`, note that it blocks publishing.
- **M15. Scaffold leftovers.** `find . -path ./node_modules -prune -o -name '*{{*' -print` finds nothing. A match means the project was generated on Windows by `create-wdk-module` 1.0.0-beta.4 or earlier; regenerate it on macOS or Linux, or with a release newer than 1.0.0-beta.4. `grep -rnIE "TODO|FIXME" --exclude-dir=node_modules --exclude-dir=.git .` finds nothing. The scaffold leaves `TODO` markers in `src/`, `tests/`, and `SECURITY.md`, and each one must be resolved and removed. List every match.
- **M16. Lint and types.** `npm run lint` passes; note what the lint configuration leaves out. The published declarations match the code and keep their documentation. In a JavaScript module (JSDoc-typed `.js`), they're edited by hand: don't run `npm run build:types` or any script that regenerates `types/`, and if `prepack`, the release workflow or another publish step regenerates `types/`, fail (major), because what ships isn't what was reviewed. The command below packs with `--ignore-scripts`, so it checks the committed declarations. In a TypeScript module, `tsc` emits the declarations from the source: run the build the release workflow runs, drop `--ignore-scripts` from the command, and check that the public declarations keep their doc comments. Pass when the command prints nothing:

  ```bash
  DIR="$(mktemp -d)"; NAME="$(node -p 'require("./package.json").name')"
  TARBALL="$DIR/$(npm pack --ignore-scripts --silent --pack-destination "$DIR")"
  tar -tzf "$TARBALL" | sed 's|^package/||' > "$DIR/files"
  node -e 'const f = new Set(require("fs").readFileSync(process.argv[1], "utf8").split("\n")), p = require("./package.json"), w = v => typeof v === "string" ? [v] : Object.values(v ?? {}).flatMap(w), c = s => s.replace(/^\.\//, ""), t = c(p.types ?? "")
  for (const s of [p.main, p.types, ...w(p.exports)].filter(Boolean).map(c)) if (!f.has(s) && !(s === t && f.has(s.replace(/\/$/, "") + "/index.d.ts"))) console.log("missing:", s)' "$DIR/files"
  (cd "$DIR" && npm init -y >/dev/null && npm install "$TARBALL" typescript >/dev/null && echo "import * as m from '$NAME'; export { m }" > check.ts && npx tsc --noEmit --strict --module nodenext --moduleResolution nodenext check.ts | grep -F -e check.ts -e "node_modules/$NAME/")
  ```

  `missing:` is a file named in `main`, `types`, or `exports` that the tarball lacks; only the top-level `types` may name a folder, whose `index.d.ts` must ship. A missing declarations file is a critical fail. The remaining lines are type errors in this package's shipped declarations; errors inside other packages are a note, not a fail.
- **M17. Dependencies.** Every entry in `dependencies` is imported and used by `src/`, `types/`, `index.js`, or `bare.js`, directly or as a target in an import map such as `imports.json`. Nothing they import is only in `devDependencies`.
- **M18. Packed install.** Pass when the install succeeds and the last command prints exactly one version. In a JavaScript module, add `--ignore-scripts` to `npm pack`, as in M16, so a `prepack` can't rewrite the committed `types/`:

  ```bash
  DIR="$(mktemp -d)"
  TARBALL="$DIR/$(npm pack --silent --pack-destination "$DIR")"
  (cd "$DIR" && npm init -y >/dev/null && npm install "$TARBALL" @tetherto/wdk && npm ls @tetherto/wdk-wallet --all | grep -o 'wdk-wallet@[^ ]*' | sort -u)
  ```

  `npm ls` exits 0 even when it finds two versions, so read the printed list. If a dependency pins the second copy, name that dependency's exact `@tetherto/wdk-wallet` pin as the cause.

### Behavior

- **M19. Tests.** `npm test` passes, and `grep -rnE "(test|it)\.todo" tests` finds nothing. Test runners report a suite of only `todo` tests as passed, so a pass needs real tests. Each public method the module defines or overrides has at least one passing test, and each `@throws` in `src/` has a test that triggers it through a public method. An inherited `@throws` the module can never throw is removed, not tested.
- **M20. Main flow.** A test runs the main flow through `@tetherto/wdk` and a real wallet package, with no mocks or stubs of the wallet, the provider API, or the chain, on a fork at a known block, or on a local dev chain started from a fixed state (such as Bitcoin regtest, TRON TRE, or `solana-test-validator`). If the chain or provider can run on neither, an automated live run replaces it: on a testnet where one can run the flow, otherwise on mainnet, for example when the provider's API serves mainnet only. A mainnet run is opt-in behind an environment variable, so `npm test` and CI skip it, spends the smallest practical amounts from a test wallet, and the README gives the reason. A mainnet fork at the latest block can replace the mainnet run when the provider quotes for a mainnet address that holds the input and the test impersonates that address on the fork. Don't run a mainnet write unless the user allows real funds: check the test code and the transaction hashes in the request, and mark the run itself "partly not run". If no live run is possible either, an approved waiver in the README replaces this item. Each write in the flow checks the fee it returns against the chain and its effect on chain, such as the balances or the transfer event. Give the block height, or the network and transaction hash, for the review request. For a wallet module, the real wallet package is the module itself; the main flow still goes through `@tetherto/wdk` `registerWallet()`, because Core wraps accounts in a policy proxy and runs middleware on derivation. The main flow is:
  - **wallet:** `registerWallet()`, `getAccount()`, read a balance, sign, and send one transfer, or for a multisig, propose and execute one transaction;
  - **protocol:** `registerWallet()`, `registerProtocol()`, get the protocol from the account, and run its main operation, such as `swap()`, `bridge()`, `supply()`, `buy()`, or `createDepositAddress()`.
- **M21. Live coverage.** Live tests include at least one read or quote per supported network, and one complete write per flow kind, on a network M20 allows: a fork, a local dev chain, a testnet, or an opt-in mainnet run. A flow kind is each distinct write path the module implements, such as same-chain or cross-chain, and with or without a prior approval. The README lists any missing live coverage as a known gap, with the reason.
- **M22. Disposal.** If the module holds extra state, tests dispose through both the account and the manager and assert the state is gone.
- **M23. Bare runtime.** The main flow runs from the packed Bare entry with `bare <file>`, not through `npm test`, or the README documents an approved waiver. A test that only imports the entry does not count. If there is no main-flow test, fail.
- **M24. Companion skills.** Run `wdk-review-jsdocs`, `wdk-review-dts`, `wdk-review-errors`, and `wdk-review-tests`. Report each skill's Required violations, and its Style findings as counts only. Style findings never fail this item. Count a finding once per rule and failure mode, with the number of sites in parentheses. A finding already reported under another skill or an M item is reported once; the others say "same cause as …". `wdk-review-jsdocs` and `wdk-review-tests` both number their rules R1, R2, …

### Documentation

- **M25. README.** It has install steps, a runnable example, configuration, supported chains and operations, errors with caller actions, fees and fee caps, known limitations, supported WDK versions, and support contacts. An example is runnable when it runs as written once the documented configuration and environment variables are set. Without the credentials to run it, mark the item partly not run. List what is missing.
- **M26. Changelog.** `CHANGELOG.md` records each release, with migration steps for breaking changes.
- **M27. Security policy.** `SECURITY.md` says how to report a vulnerability privately.
- **M28. Caveats.** Each caveat that applies (bundler, Bare, credentials, real funds) exists and sits next to the run commands, not only in example comments. A missing caveat is a fail.
- **M29. Credentials.** The repository holds no real credentials. If tests or examples read `process.env`, `.env.example` lists every variable they read.
- **M30. Example assets.** Examples in the README, `examples/` and `.env.example` defaults (not test fixtures) use Tether assets or neutral placeholders for every token they move: each side of a swap or bridge, a transfer, a deposit. A pair with only one Tether side, such as native ETH → USD₮, fails; USD₮ → XAU₮ passes. The native coin may appear only as the fee token, or in a wallet module's own transfer on a chain that has no Tether asset.
