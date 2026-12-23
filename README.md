# Rayls `teleportToPublicChain` access-gate review

This repository covers one narrow sub-question — the public-chain
exit path on Rayls Sovereign — and documents exactly what was checked, what
was found, and what was **not** attempted.

**This is a code-reading audit plus an unmodified run of the upstream test
suite. It is not a vulnerability report, not a security audit, and it
contains no exploit or proof-of-concept code.** See [AUDIT.md](AUDIT.md) for
the full write-up and [AUDIT.md's closing section](AUDIT.md#why-there-is-no-working-poc-in-this-repository)
for why a working exploit harness was deliberately not built, even though
the original intent was a bug-bounty submission.

## What's in this repo

| File | What it is |
|---|---|
| `AUDIT.md` | The write-up: the claim being checked, the relevant source excerpts, and what the upstream tests do and do not cover.|
| `results/forge-security.log` | Full, unedited console output of `forge test --match-path "src/test/unit/security/*.t.sol" -vv` against the upstream repository, no code changed on this side. |
| `.github/workflows/reproduce.yml` | Re-runs the same command on GitHub's own servers so anyone — including from a phone browser — can confirm the log wasn't hand-edited. |

## Versions

| Component | Version |
|---|---|
| Target repo | [`raylsnetwork/rayls-sovereign-contracts`](https://github.com/raylsnetwork/rayls-sovereign-contracts) |
| Commit audited | `ed8863885c8ed5d5d317d47a34c063907192687a` (2026-10-15) |
| License (target repo) | Apache License 2.0 |
| Foundry (forge) | 1.7.1 (`4072e48705af9d93e3c0f6e29e93b5e9a40caed8`) |
| Solidity compiler | 0.8.24 (official `solc-static-linux` release binary) |
| Test run date | 2026-12-23 |

## Steps to reproduce

You do not need Foundry, Solidity, or a blockchain running on your own
device — GitHub's servers do the work. From any browser (a phone browser
is fine):

1. Fork or upload this repository to your own GitHub account.
2. Open the **Actions** tab of your copy.
3. Run the **"Reproduce upstream security tests"** workflow (or just push
   a commit — it also runs automatically).
4. Open the finished run and expand the **"Run forge test"** step. You'll
   see the same `382 tests passed, 0 failed, 0 skipped` line as in
   `results/forge-security.log`, produced fresh on GitHub's own machine —
   not copied from this repo.

### If you do have a computer with Foundry installed

```bash
git clone --depth 1 https://github.com/raylsnetwork/rayls-sovereign-contracts
cd rayls-sovereign-contracts
git checkout ed8863885c8ed5d5d317d47a34c063907192687a
forge test --match-path "src/test/unit/security/*.t.sol" -vv
```

No file in the cloned repository is modified. The command only runs tests
that Rayls themselves wrote and published.

## Limitations

- Static code reading plus one unmodified run of the target repo's own
  test suite — no new executable test was written against the specific
  question this audit asks (whether an unbound governance reference can
  occur on a real deployment path).
- Covers only the Privacy Node / Sovereign-ledger side of the bridge.
  Says nothing about the relayer, the Public Chain mirror contracts, the
  Private Network Hub, or any live Rayls deployment's actual
  configuration.
- `teleportToPublicChain` and the rest of that "vanilla, atomic" teleport
  function family carry `@custom:deprecated` tags in the source itself —
  see AUDIT.md for what that means for how this should be cited.
- No proof-of-concept exploit was built or run, by design — see AUDIT.md.

## License note

The quoted source excerpts in `AUDIT.md` are from
`raylsnetwork/rayls-sovereign-contracts`, Apache License 2.0. This
repository's own files (`AUDIT.md`, this `README.md`, the workflow file)
are original work written for this review.
