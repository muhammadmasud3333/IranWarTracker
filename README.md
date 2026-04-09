# IranWarTracker

This project contains a sample Ethereum smart contract design for tracking reports related to the Iran war.

## Contract purpose

The `IranWarTracker` contract allows anyone to submit war-related events and retains the following features:

- public, transparent report storage
- off-chain detail hashing for lower gas costs
- verifier role for verifying or disputing reports
- owner-managed sources and verifier access
- category-based query support

## Included files

- `contracts/IranWarTracker.sol` — Solidity contract skeleton for event reporting and verification

## How it works

- `submitReport(...)` stores report metadata on-chain and references a hashed description
- `verifyReport(...)`, `disputeReport(...)`, and `resolveReport(...)` let trusted verifiers change report state
- `addSource(...)` records source metadata that can be attached to reports
- anyone can call `getReportsByCategory(...)` to retrieve report IDs for a given event category

## Notes

The contract is intentionally minimal and keeps private details off-chain using `bytes32 descriptionHash`, which can represent an IPFS CID or other external proof of the report content.

## Setup and testing

1. Install dependencies:
   ```bash
   npm install
   ```
2. Compile the contract:
   ```bash
   npm run compile
   ```
3. Run the tests:
   ```bash
   npm test
   ```

The repository now includes a Hardhat scaffold and a sample test file at `test/IranWarTracker.test.js`.
