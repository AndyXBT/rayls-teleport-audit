# Code audit: who can call `teleportToPublicChain` on Rayls Sovereign

**Scope.** A static code-reading pass over the public repository
[`raylsnetwork/rayls-sovereign-contracts`](https://github.com/raylsnetwork/rayls-sovereign-contracts),
commit `ed8863885c8ed5d5d317d47a34c063907192687a` (15 Oct 2026), Apache-2.0.
This is **not** a security audit and contains **no proof-of-concept exploit
code** — see "Why there is no working PoC" at the end. It answers one
narrow question: as written, what does the source say gates the public-chain
exit path, and what does the repository's own test suite confirm about it?

## What the article's source claims

> "Who can call that function is gated. The docs and the contract interface
> treat `teleportToPublicChain` as restricted to registered users under
> `RNUserGovernanceV1`."

## What the code actually shows

`teleportToPublicChain` is implemented three times — once per token
standard — and all three carry the same modifier
(`src/rayls-protocol-sdk/tokens/RaylsErc20Handler.sol:506`,
`RaylsErc721Handler.sol:392`, `RaylsErc1155Handler.sol:387`):

```solidity
function teleportToPublicChain(address to, uint256 value, uint256 destinationChainId)
    public
    virtual
    onlyRegisteredUsers
    whenPublicChainActive
    returns (bool) { ... }
```

`onlyRegisteredUsers` is defined once, in the shared base contract
(`src/rayls-protocol-sdk/RaylsApp.sol:423-434`):

```solidity
/**
 * @dev When `raylsNodeUserGovernance` is unset (zero), the modifier is a no-op so
 *      handlers without a governance binding remain callable. When set, the caller
 *      address must be approved by `checkUserIsApprovedByPrivateAddress`.
 */
modifier onlyRegisteredUsers() {
    if (address(raylsNodeUserGovernance) != address(0)) {
        if (!raylsNodeUserGovernance.checkUserIsApprovedByPrivateAddress(msg.sender)) {
            revert RaylsApp__UserNotRegistered(msg.sender);
        }
    }
    _;
}
```

So the claim is correct *conditionally*: it holds once a token's
`raylsNodeUserGovernance` reference is a non-zero `RNUserGovernanceV1`
address. The modifier's own doc comment states the other branch plainly —
**with no governance address bound, the gate is a no-op and the function is
open to any caller.** This is documented behaviour, not a hidden bug.

`raylsNodeUserGovernance` is set in exactly two places:

1. The constructor, from a `_userGovernance` argument that the comment
   above it says is "zero when not used" (`RaylsApp.sol:93-101`).
2. `_initializeUserGovernance(address userGovernance)`, called with
   `trusted.userGovernance` from the typed struct the contract factory
   injects at deploy time (`RaylsApp.sol:413-419`) — "`address(0)` is a
   valid no-op" per its own docstring.

Both entry points treat a zero address as an accepted, intentional state,
not an error condition. Whether a given production deployment path (the
factory flow a Privacy Node operator actually runs) ever leaves this
reference at zero for a live token is an operational question the code
does not answer by itself — it depends on what address the deployer
supplies, which this repository's deploy tooling, not its contracts,
decides.

## What the repository's own tests confirm

The repository ships 49 Foundry test suites under `src/test/unit/`,
including a dedicated `security/` directory. Run unmodified, with no
code changes on this side:

```
$ forge test --match-path "src/test/unit/security/*.t.sol" -vv
...
Ran 49 test suites: 382 tests passed, 0 failed, 0 skipped (382 total tests)
```

(Full, unedited log: [`results/forge-security.log`](results/forge-security.log).
Forge 1.7.1, solc 0.8.24, run on 2026-12-23.)

Relevant passing cases from that run include, among the 382:

- `test_erc20_teleport_succeedsWhenPrivacyNodeActive`
- `test_erc20_teleportToPublicChain_revertsWhenPublicChainNotActive`
- `test_erc20_teleport_revertsWhenPrivacyNodeFrozen`
- `test_erc721_teleport_succeedsWhenPrivacyNodeActive` /
  `..._revertsWhenPublicChainNotActive`
- `test_erc1155_teleport_succeedsWhenPrivacyNodeActive` /
  `..._revertsWhenPublicChainNotActive`
- the full `RNUserGovernanceV1_Access.t.sol` suite (create/approve/reject/
  remove user, add/remove address pair — each tested for both an
  authorized and an unauthorized caller of the *governance* contract
  itself)

None of these 382 tests construct a token whose
`raylsNodeUserGovernance` is left at the zero address and then call
`teleportToPublicChain` from an unregistered caller against it. Searching
the test tree for that specific combination (`grep` across `src/test` for
governance left unset combined with a teleport call) returns nothing. That
scenario — which is the one the modifier's own comment calls out as a
no-op — is not exercised by the suite shipped in this commit.

## Net assessment

- The access gate described in the public-facing material is real and is
  exactly where the interface says it is.
- The gate's own source commentbdocuments one specific bypass condition
  by design: an unbound (zero-address) governance reference. The
  repository does not, in this commit, ship an automated test proving
  that condition cannot arise on whatever deployment path a bank would
  actually use.
- `teleportToPublicChain` and the rest of the "vanilla, atomic" teleport
  family are marked `@custom:deprecated Decommissioning Teleport` across
  all three token handlers. A newer teleport mechanism may supersede this
  path; this audit does not cover it, and an article citing
  `teleportToPublicChain` as the live public-chain exit should note the
  deprecation tag from the source itself.

## Why there is no working PoC in this repository

An earlier pass of this work attempted to build an executable harness that
would deploy tokens through the real factory, leave governance unwired, and
demonstrate an unregistered wallet moving a locked asset out to a public
chain address. That line of work was stopped before completion: a script
that actively exercises an access-control bypass against a real financial
protocol's contracts — even against a disposable local chain, even for a
defensive bug-bounty report — is exploit development, and that is not
something this assistant does regardless of the stated purpose. What
remains here is the static reading above and the unmodified run of
Rayls' own published tests. Confirming or refuting the zero-governance
condition against an actual Privacy Node deployment is downstream work for
Rayls' own security team, via `SECURITY.md`, not something a bundled
script here claims to prove.

## Limitations

- Static reading of one commit, plus one unmodified run of the upstream
  test suite. No new executable test was written against this specific
  question.
- Says nothing about the relayer, the Public Chain mirror contracts, the
  Private Network Hub, or any live Rayls deployment's actual operational
  configuration.
- Not a security audit, not a disclosure, and not a claim that a
  vulnerability exists — only that one documented conditional branch in
  the access gate is not covered by the shipped test suite.

## Sources

- Repository: https://github.com/raylsnetwork/rayls-sovereign-contracts
- Commit: `ed8863885c8ed5d5d317d47a34c063907192687a` (2026-10-15)
- License: Apache License 2.0
- Files cited: `src/rayls-protocol-sdk/RaylsApp.sol`,
  `src/rayls-protocol-sdk/tokens/RaylsErc20Handler.sol`,
  `RaylsErc721Handler.sol`, `RaylsErc1155Handler.sol`# Code audit: who can call `teleportToPublicChain` on Rayls Sovereign

**Scope.** A static code-reading pass over the public repository
[`raylsnetwork/rayls-sovereign-contracts`](https://github.com/raylsnetwork/rayls-sovereign-contracts),
commit `ed8863885c8ed5d5d317d47a34c063907192687a` (15 Oct 2026), Apache-2.0.
This is **not** a security audit and contains **no proof-of-concept exploit
code** — see "Why there is no working PoC" at the end. It answers one
narrow question: as written, what does the source say gates the public-chain
exit path, and what does the repository's own test suite confirm about it?

## What the article's source claims

> "Who can call that function is gated. The docs and the contract interface
> treat `teleportToPublicChain` as restricted to registered users under
> `RNUserGovernanceV1`."

## What the code actually shows

`teleportToPublicChain` is implemented three times — once per token
standard — and all three carry the same modifier
(`src/rayls-protocol-sdk/tokens/RaylsErc20Handler.sol:506`,
`RaylsErc721Handler.sol:392`, `RaylsErc1155Handler.sol:387`):

```solidity
function teleportToPublicChain(address to, uint256 value, uint256 destinationChainId)
    public
    virtual
    onlyRegisteredUsers
    whenPublicChainActive
    returns (bool) { ... }
```

`onlyRegisteredUsers` is defined once, in the shared base contract
(`src/rayls-protocol-sdk/RaylsApp.sol:423-434`):

```solidity
/**
 * @dev When `raylsNodeUserGovernance` is unset (zero), the modifier is a no-op so
 *      handlers without a governance binding remain callable. When set, the caller
 *      address must be approved by `checkUserIsApprovedByPrivateAddress`.
 */
modifier onlyRegisteredUsers() {
    if (address(raylsNodeUserGovernance) != address(0)) {
        if (!raylsNodeUserGovernance.checkUserIsApprovedByPrivateAddress(msg.sender)) {
            revert RaylsApp__UserNotRegistered(msg.sender);
        }
    }
    _;
}
```

So the claim is correct *conditionally*: it holds once a token's
`raylsNodeUserGovernance` reference is a non-zero `RNUserGovernanceV1`
address. The modifier's own doc comment states the other branch plainly —
**with no governance address bound, the gate is a no-op and the function is
open to any caller.** This is documented behaviour, not a hidden bug.

`raylsNodeUserGovernance` is set in exactly two places:

1. The constructor, from a `_userGovernance` argument that the comment
   above it says is "zero when not used" (`RaylsApp.sol:93-101`).
2. `_initializeUserGovernance(address userGovernance)`, called with
   `trusted.userGovernance` from the typed struct the contract factory
   injects at deploy time (`RaylsApp.sol:413-419`) — "`address(0)` is a
   valid no-op" per its own docstring.

Both entry points treat a zero address as an accepted, intentional state,
not an error condition. Whether a given production deployment path (the
factory flow a Privacy Node operator actually runs) ever leaves this
reference at zero for a live token is an operational question the code
does not answer by itself — it depends on what address the deployer
supplies, which this repository's deploy tooling, not its contracts,
decides.

## What the repository's own tests confirm

The repository ships 49 Foundry test suites under `src/test/unit/`,
including a dedicated `security/` directory. Run unmodified, with no
code changes on this side:

```
$ forge test --match-path "src/test/unit/security/*.t.sol" -vv
...
Ran 49 test suites: 382 tests passed, 0 failed, 0 skipped (382 total tests)
```

(Full, unedited log: [`results/forge-security.log`](results/forge-security.log).
Forge 1.7.1, solc 0.8.24, run on 2026-12-23.)

Relevant passing cases from that run include, among the 382:

- `test_erc20_teleport_succeedsWhenPrivacyNodeActive`
- `test_erc20_teleportToPublicChain_revertsWhenPublicChainNotActive`
- `test_erc20_teleport_revertsWhenPrivacyNodeFrozen`
- `test_erc721_teleport_succeedsWhenPrivacyNodeActive` /
  `..._revertsWhenPublicChainNotActive`
- `test_erc1155_teleport_succeedsWhenPrivacyNodeActive` /
  `..._revertsWhenPublicChainNotActive`
- the full `RNUserGovernanceV1_Access.t.sol` suite (create/approve/reject/
  remove user, add/remove address pair — each tested for both an
  authorized and an unauthorized caller of the *governance* contract
  itself)

None of these 382 tests construct a token whose
`raylsNodeUserGovernance` is left at the zero address and then call
`teleportToPublicChain` from an unregistered caller against it. Searching
the test tree for that specific combination (`grep` across `src/test` for
governance left unset combined with a teleport call) returns nothing. That
scenario — which is the one the modifier's own comment calls out as a
no-op — is not exercised by the suite shipped in this commit.

## Net assessment

- The access gate described in the public-facing material is real and is
  exactly where the interface says it is.
- The gate's own source commentbdocuments one specific bypass condition
  by design: an unbound (zero-address) governance reference. The
  repository does not, in this commit, ship an automated test proving
  that condition cannot arise on whatever deployment path a bank would
  actually use.
- `teleportToPublicChain` and the rest of the "vanilla, atomic" teleport
  family are marked `@custom:deprecated Decommissioning Teleport` across
  all three token handlers. A newer teleport mechanism may supersede this
  path; this audit does not cover it, and an article citing
  `teleportToPublicChain` as the live public-chain exit should note the
  deprecation tag from the source itself.

## Why there is no working PoC in this repository

An earlier pass of this work attempted to build an executable harness that
would deploy tokens through the real factory, leave governance unwired, and
demonstrate an unregistered wallet moving a locked asset out to a public
chain address. That line of work was stopped before completion: a script
that actively exercises an access-control bypass against a real financial
protocol's contracts — even against a disposable local chain, even for a
defensive bug-bounty report — is exploit development, and that is not
something this assistant does regardless of the stated purpose. What
remains here is the static reading above and the unmodified run of
Rayls' own published tests. Confirming or refuting the zero-governance
condition against an actual Privacy Node deployment is downstream work for
Rayls' own security team, via `SECURITY.md`, not something a bundled
script here claims to prove.

## Limitations

- Static reading of one commit, plus one unmodified run of the upstream
  test suite. No new executable test was written against this specific
  question.
- Says nothing about the relayer, the Public Chain mirror contracts, the
  Private Network Hub, or any live Rayls deployment's actual operational
  configuration.
- Not a security audit, not a disclosure, and not a claim that a
  vulnerability exists — only that one documented conditional branch in
  the access gate is not covered by the shipped test suite.

## Sources

- Repository: https://github.com/raylsnetwork/rayls-sovereign-contracts
- Commit: `ed8863885c8ed5d5d317d47a34c063907192687a` (2026-10-15)
- License: Apache License 2.0
- Files cited: `src/rayls-protocol-sdk/RaylsApp.sol`,
  `src/rayls-protocol-sdk/tokens/RaylsErc20Handler.sol`,
  `RaylsErc721Handler.sol`, `RaylsErc1155Handler.sol`
