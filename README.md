
# Merkle Airdrop (Foundry sample)

✅ This repository demonstrates a small Foundry project implementing a Merkle-based token airdrop with EIP-712 signed claims. It contains the contracts, unit tests, and helper scripts to generate Merkle trees and interact with the deployed contracts.

---

## Table of contents

- What this project is
- Contracts and responsibilities
- How the airdrop works (flow)
- Tests and what they cover
- Scripts and how to use them
- Development / running tests (Foundry commands)
- Notes & next steps

---

## What this project is

This repository is a hands-on example of a Merkle airdrop written in Solidity and intended to be run / tested with Foundry (forge, anvil, cast). The airdrop requires claimants to provide a Merkle proof for an allowance in a pre-generated Merkle tree and verify that the claimant actually signed a claim using EIP-712 typed signatures.

Key ideas showcased:
- Merkle tree proof verification for compact inclusion proofs
- Use of EIP-712 typed data to validate claim signatures
- Safe ERC-20 transfers with OpenZeppelin's SafeERC20 helpers
- A small ERC-20 token contract to mint and fund the airdrop

---

## Contracts and responsibilities

Files of interest (top-level `src/`):

- `MerkleAirdrop.sol`
	- Implements the airdrop contract
	- Stores immutable merkle root and airdrop token (IERC20)
	- Main function: `claim(address account, uint256 amount, bytes32[] calldata merkleProof, uint8 v, bytes32 r, bytes32 s)`
	- Uses EIP-712 typed data (`getMessageHash`) to form the signed message and validate signatures
	- Uses OpenZeppelin `MerkleProof` to verify inclusion in the merkle tree
	- Prevents double claims via a `mapping(address => bool) s_hasClaimed`
	- Emits `Claimed(account, amount)` and `MerkleRootUpdated(bytes32)`

- `BagelToken.sol`
	- Minimal ERC-20 (`ERC20`) token used to fund the airdrop
	- Owner-only `mint(address, uint256)` for test / local usage

Other useful libs in the repo:

- `murky/` and `script/MakeMerkle.s.sol`: utilities used to generate Merkle trees and serialize inputs/outputs

---

## How the airdrop works (flow)

1. Off-chain: Build a leaf list that maps eligible addresses to amounts (e.g., 0xabc => 25 * 1e18). The repo includes generator scripts to produce JSON inputs.
2. Off-chain: Generate a Merkle tree and proofs for each leaf; export a root and per-address proof. `script/GenerateInput.s.sol` & `script/MakeMerkle.s.sol` automate this inside the Foundry environment.
3. Deploy the airdrop contract with the Merkle root and the ERC-20 token funded with the sum of airdropped amounts.
4. Each user signs an EIP-712 typed message (AirdropClaim(address account,uint256 amount)). The on-chain contract verifies that signature matches the account being claimed for.
5. Claim: A transactor (could be the user or a helper/gas payer) calls `claim(account, amount, merkleProof, v, r, s)`.
	 - contract checks the signature matches `account` and signature params (`v,r,s`) are valid
	 - contract checks the Merkle proof against the stored merkle root
	 - if valid and not already claimed, transfer tokens to `account` using `SafeERC20`

---

## Tests and what they cover

Tests are written with Foundry under `test/` using `forge-std` utilities.

- `test/MerkleAirdrop.t.sol` (primary test)
	- `setUp()` deploys contracts (uses `script/DeployMerkleAirdrop.s.sol` in non-zk-sync environments or deploys manually in the test)
	- `testUsersCanClaim()` — ensures:
		- the user signs the typed message off-chain (simulated in tests with `vm.sign`)
		- a gas payer address invokes `claim()` using supplied (v, r, s) signature values and a known proof array
		- the user's token balance increases by the expected amount

Notes on test coverage
- The tests show the core happy-path (valid signature + valid proof => token transfer). They do not exhaustively exercise all failure modes (invalid proof, invalid signature, double-claim) — adding negative tests would be a good follow-up.

---

## Scripts and how to use them

Helpful scripts are in `script/` and are built with `forge script` style patterns.

- `script/GenerateInput.s.sol` — generates `script/target/input.json` containing addresses and amounts for the merkle generator.
- `script/MakeMerkle.s.sol` — reads `script/target/input.json`, generates merkle leafs, proofs and root, and writes `script/target/output.json` (proof / leaf / root data).
- `script/DeployMerkleAirdrop.s.sol` — sample foundry script which deploys `BagelToken` and `MerkleAirdrop` and funds the airdrop contract.
- `script/Interact.s.sol` — example of a small script to call `claim()` with a precomputed signature and proof (useful in development / demo).

How to run the scripts (example):

```bash
# generate a JSON input containing addresses + amounts
forge script script/GenerateInput.s.sol --broadcast

# create the merkle output, proofs and root
forge script script/MakeMerkle.s.sol --broadcast

# deploy the token + airdrop
forge script script/DeployMerkleAirdrop.s.sol --rpc-url <URL> --private-key <KEY>

# claim (example using the Interact script)
forge script script/Interact.s.sol --rpc-url <URL> --private-key <KEY>
```

Note: the scripts are designed for use with Foundry and optionally with `foundry-devops` helper tools present in the repo.

---

## Development / running tests (Foundry)

Install foundry if you haven't: https://book.getfoundry.sh/getting-started/installation

Typical commands (local dev):

```bash
# compile contracts
forge build

# run tests
forge test

# run anvil (local chain)
anvil
```

If you want a minimal quick-run locally, `forge test` will execute tests in `test/` and simulate the signing / vm environment — no external networks are required.

---

## Notes & next improvements

- Add negative-path tests (invalid proof, invalid signature, double-claim reverts) to improve coverage.
- Introduce staking or claim windows (timelocks/pauses) depending on desired airdrop policy.
- Consider a merkle root upgrade scheme if the airdrop needs to be updated/extended securely.

---

If you want, I can also add more detailed test cases, a tutorial/example showing how to generate signatures for real users, or expand negative tests for the airdrop contract.

Happy to expand — tell me what you'd like next! 🚀
