# MultiSig Wallet

A Solidity-based Multi-Signature Wallet designed to improve security by requiring multiple owners to approve a transaction before execution.

## Features

* **Multiple Owners**: Supports a list of wallet owners defined at deployment.
* **Configurable Confirmation Threshold**: Set the number of required approvals for transactions.
* **Submit Transactions**: Any owner can submit a new transaction.
* **Approve Transactions**: Owners can approve pending transactions.
* **Execute Transactions**: Once enough approvals are collected, the transaction can be executed.
* **Prevent Double Approvals**: Each owner can only approve a transaction once.

## How It Works

1. **Submit**: An owner submits a transaction with a target address, value, and optional data.
2. **Approve**: Owners approve the transaction individually.
3. **Execute**: When the required approval count is reached, anyone can execute the transaction.

## Contract Structure

* `owners`: Array of owner addresses.
* `isOwner`: Mapping to quickly check if an address is an owner.
* `required`: Number of approvals required.
* `Transaction struct`: Contains `to`, `value`, `data`, and `executed` fields.
* `transactions`: Array storing submitted transactions.
* `approved`: Mapping that tracks which owner approved which transaction.

## Basic Functions

* **submitTransaction(address _to, uint _value, bytes calldata _data)**
* **approveTransaction(uint txId)**
* **executeTransaction(uint txId)**
* **getTransaction(uint txId)**

## Modifiers

* `onlyOwner`: Restricts function access to wallet owners.
* `txExists`: Ensures the transaction exists.
* `notExecuted`: Ensures the transaction hasn't been executed.
* `notApproved`: Ensures the owner hasn't already approved the transaction.

## Usage

1. Deploy the contract with:

   * An array of owner addresses.
   * The number of required approvals.
2. Use the exposed functions to submit, approve, and execute transactions.

## Example Workflow

```solidity
// Owner submits a transaction
submitTransaction(0xRecipientAddress, 1 ether, "0x");

// Owners approve it
approveTransaction(0);
approveTransaction(0);

// Execute once required approvals met
executeTransaction(0);
```

## Requirements

* Solidity ^0.8.0 recommended
* Works well with tools like Remix, Foundry, or Hardhat

## Security Notes

* Ensure owners are trusted parties.
* Required approvals should be less than or equal to total owners.
* Avoid adding contract addresses as owners unless intentional.

## License

MIT License
