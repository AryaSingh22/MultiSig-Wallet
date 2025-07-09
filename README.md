# 🔐 MultiSig Wallet – Solidity Smart Contract

This is a simple and secure **Multi-Signature Wallet** written in Solidity, enabling multiple owners to manage and approve transactions collectively.

## 📜 Overview

A multi-signature (multi-sig) wallet requires a minimum number of approvals (confirmations) from a group of owners before executing a transaction. This ensures improved security for handling valuable assets or making sensitive contract calls.

- ✅ Only designated owners can submit or confirm transactions
- ✅ Transactions execute only after reaching the required confirmations
- ✅ Supports sending ETH or executing arbitrary contract calls with data payloads

## 🛠️ Features

- `submitTransaction`: Submit a new transaction for approval
- `confirmTransaction`: Confirm a pending transaction
- `executeTransaction`: Automatically executed when confirmation threshold is met
- `getConfirmationsCount`: Get total confirmations for a transaction
- `isConfirmed`: Check if a transaction has enough confirmations
- `receive()`: Accept ETH deposits

## 🧩 Structure

### Transaction Struct:
```solidity
struct Transaction {
    address payable destination;
    uint value;
    bool executed;
    bytes data;
}
```
### Mappings:
- transactions[uint]: Stores submitted transactions

- confirmations[uint][address]: Tracks confirmations from owners

## 🚀 Deployment
###Constructor parameters:

constructor(address[] memory _owners, uint _confirmations)

- _owners: Array of owner addresses

- _confirmations: Minimum number of approvals required

💡 Example:

["0xOwner1", "0xOwner2", "0xOwner3"], 2

## 📦 Usage
- Deposit ETH
Send ETH directly to the contract address using any wallet.

- Submit a transaction
submitTransaction(address payable destination, uint value, bytes memory data)

- Confirm a transaction
confirmTransaction(uint transactionId)

- Execute a transaction
Automatically triggered when confirmations reach the required number.

## 🛡️ Security Considerations
- Prevents unauthorized access (only owners can submit/confirm)

- Confirms and executes transactions atomically

- Mitigates single-point-of-failure with multiple approvals

## 📄 License
MIT License

Feel free to fork, contribute, or suggest improvements!




