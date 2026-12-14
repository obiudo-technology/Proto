# Obiudo Proto

The gRPC contract between `obiudo-core` (NestJS) and `obiudo-processor` (Go).

- **Sources:**
  - `proto/obiudo/execution/v1/execution.proto`: moving money on payment rails. `ExecutionService` (hosted by the processor: `Execute`, `GetExecution`, `GetQuote`) and, since `v0.6.0`, `ExecutionEventsService` (hosted by Core: `ReportExecutionEvent`, the final outcome of a payout).
  - `proto/obiudo/collection/v1/collection.proto` (since `v0.5.0`): NGN collection. `CollectionService` (hosted by the processor: `ProvisionAccount`, `ListDeposits`) and `CollectionEventsService` (hosted by Core: `RecordDeposit`); since `v0.7.0`, a `Deposit` can carry its `Sender` (name, bank, account number, interbank session id) when the provider reports it.
  - `proto/obiudo/payout/v1/payout.proto` (since `v0.6.0`): where payouts can go. `BankDirectoryService` (hosted by the processor: `ListBanks`, `LookupBankAccount`, and since `v0.8.0` `GetPayoutForm`, a country's payout methods and the form each one needs). Since `v0.8.0`, `ExecuteRequest.destination_recipient` carries a recipient described by that form, and `GetQuoteRequest.destination_type` names the payout method a price is for.
- **Go:** generated into `gen/go/` and committed. Import `github.com/obiudo-technology/Proto/gen/go/obiudo/<area>/v1` for `execution` (package `executionv1`), `collection` (`collectionv1`) and `payout` (`payoutv1`).
- **TypeScript (Core):** loads the `.proto` at runtime. Install with `"obiudo-proto": "github:obiudo-technology/Proto#<tag>"`.

## Working on the contract

Only Docker is needed. Every command runs in a pinned toolchain container (buf + Go + generators, see `Dockerfile`):

```sh
make generate   # regenerate gen/go after editing a .proto; commit the result
make check      # lint, format, breaking-change check, generate, build (what CI runs)
make format     # auto-format .proto files
make shell      # shell inside the toolchain container
```

## Rules

- Changes are **additive only**. Never renumber, rename or remove a field, enum value or RPC. Deprecate instead. `buf breaking` enforces this in CI.
- Every release is a semver tag (`vX.Y.Z`) cut from `main`. Consumers pin tags, so a tag is never moved or deleted.
- Branches: `main` (released) and `dev` (integration) only. Work branches come from `dev` and are PR'd into `dev`; only `dev` is PR'd into `main`. `main` is protected: PR only, from `dev` only (`source-is-dev` check), owner review, CI green, merge commits only. `dev` is protected: PR only, CI green (`buf`, `generated-code`, plus `commit-messages` and `secret-scan` from `pr-checks.yml`: Conventional Commit messages with no AI or co-author attribution, and no secrets in the PR's commits; and `description` from `pr-description.yml`: the PR description follows `.github/pull_request_template.md`). Owner and code owner: `@obiudo-technology`.
