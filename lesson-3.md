# Lesson 3: Read & Write to Contracts

## Goal

Students will learn to interact with deployed contracts—reading data and writing transactions.

**Time:** 45 minutes

---

## Two Types of Operations

| Type | What it does | Costs money? | Who can do it? |
|------|--------------|--------------|----------------|
| **Call** (read) | View data from the blockchain | No | Anyone |
| **Transaction** (write) | Change data on the blockchain | Yes (gas) | Only wallet owners |

> **Call** is like looking through a window.
> **Transaction** is like opening the door and changing something.

---

## The Storage Contract

Let's work with this example:

```solidity
pragma solidity ^0.8.0;

contract Storage {
    uint256 private value;
    address public owner;

    constructor() {
        owner = msg.sender;
    }

    function setValue(uint256 _value) public {
        require(msg.sender == owner, "Not the owner");
        value = _value;
    }

    function getValue() public view returns (uint256) {
        return value;
    }
}
```

---

## Try It in Unstable

### Reading (Call)

1. Deploy the Storage contract
2. Click `getValue()` — Returns 0 (default)
3. Click `owner` — Returns your wallet address

### Writing (Transaction)

1. Click `setValue` and enter `42`
2. Confirm in MetaMask
3. Wait a moment for confirmation
4. Click `getValue()` — Now returns 42!

---

## Key Concepts

### `msg.sender`
The wallet address that called the function. Used to check permissions.

### `view` Functions
Functions that only read data. They don't change state, so they don't cost gas.

### `require()`
Checks a condition. If false, the transaction fails with an error message.

---

## Practice: Simple Storage

1. Deploy this contract:

```solidity
contract Notes {
    string public note;

    function saveNote(string memory _note) public {
        note = _note;
    }

    function readNote() public view returns (string memory) {
        return note;
    }
}
```

2. Save a note like "Meeting at 3pm"
3. Have a friend call `readNote()` — can they see it?

---

## Debugging Tip

If a transaction fails:

1. Check MetaMask for the error message
2. Common issues:
   - "Insufficient funds" — Not enough ETH for gas
   - "Not the owner" — Wrong wallet connected
   - "Execution reverted" — Contract function rejected your input

---

## Discussion Questions

1. Why do reads cost nothing but writes cost gas?
2. What happens if you try to call `setValue` from a different wallet?
3. How could you make a contract where anyone can write, but only one person can delete?

---

## Wrap-Up

**Key takeaways:**
- Calls read data (free, anyone can do it)
- Transactions write data (costs gas, requires a wallet)
- The blockchain is public—anyone can see what's stored

**Next lesson:** Learn about events and debugging!

---

*Teacher notes: Have students test with two different MetaMask accounts to see permission-based features in action.*