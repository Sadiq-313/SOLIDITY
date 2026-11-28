# Assignment 3 — Fund Me Smart Contract

**Status:** Completed — Deployed and Verified on Sepolia Testnet

## Overview

FundMe is a crowdfunding smart contract that allows users to send ETH to the contract. It uses a Chainlink ETH/USD price feed to calculate the USD value of the contributed ETH and enforces a minimum funding requirement.

The contract also restricts withdrawals so that only the contract owner can withdraw the collected funds.

## Features

- Accepts ETH contributions from users.
- Validates contributions against a minimum USD amount.
- Uses Chainlink ETH/USD price feed for price conversion.
- Tracks funders and their contributions.
- Allows the contract owner to withdraw collected ETH.

## Deployment Details

| Property | Details |
|---|---|
| Network | Sepolia Testnet |
| Contract Address | `0xc2553fc62aeDa1159Aa7b1606B1Ca0111700C4Bb` |
| Deployment Block | `12139944` |
| Verification | Sourcify & Blockscout |
| Price Feed | Chainlink ETH/USD |
| Price Feed Address | `0x694AA1769357215DE4F77645D6Fb77aD6dCa06f` |

## Chainlink Price Feed

The contract uses the Chainlink ETH/USD price feed to determine the USD value of the ETH sent by funders.

The price feed address is hardcoded in the constructor, which means the contract is configured for the specific network where that price feed exists.

Due to this network dependency, the contract cannot work correctly on Remix VM without a compatible price feed.

## Testing

### Fund Function

- Successfully funded the contract using Account 2.
- Sent `0.01 Sepolia ETH`.
- Funding transaction completed successfully.

### Withdraw Function

- Successfully withdrew the contract funds.
- The first withdrawal attempt failed because `0.01 ETH` was still entered in the Remix Value field.
- The second attempt succeeded after clearing the Value field.

### Test Status

| Function | Result |
|---|---|
| Fund | Successful |
| Withdraw | Successful |
| Contract Deployment | Successful |
| Contract Verification | Successful |

## Deployment and Verification

The contract was deployed on the Sepolia testnet and verified using:

- Sourcify
- Blockscout

## Learning Outcomes

Through this project, I practiced:

- Deploying smart contracts on a testnet.
- Using Chainlink price feeds.
- Understanding ETH-to-USD price conversion.
- Sending ETH to payable functions.
- Funding and withdrawing ETH from a smart contract.
- Interacting with deployed contracts using Remix IDE.
- Understanding the importance of selecting the correct network.
- Troubleshooting transaction failures during contract interaction.

## Important Note

The `withdraw()` function is not payable. When calling it through Remix, the Value field must remain `0 ETH` because the withdrawal function does not require additional ETH to be sent.

## Source & Learning Reference

This project is based on Patrick Collins' Fund Me project from the Cyfrin Updraft Solidity course, Section 4.

Original project repository: `foundry-fund-me`

## Review Checklist

- [ ] Copy the project source files into the local assignment directory.
- [ ] Run `forge test` again.
- [ ] Review the contract and price converter implementation.
- [ ] Review the deployment and verification details.

---

**Project:** FundMe Crowdfunding Smart Contract

**Network:** Sepolia Testnet

**Learning Resource:** Cyfrin Updraft — Patrick Collins
