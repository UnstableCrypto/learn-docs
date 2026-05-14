# Lesson 2: Deploy Your First Contract

## Goal

Students will write a simple smart contract in Solidity and deploy it to the Unstable testnet.

**Time:** 45 minutes

---

## What Is a Smart Contract?

A smart contract is a program that runs on a blockchain. When deployed, it:

- Lives forever (can't be turned off)
- Is transparent (anyone can read it)
- Executes automatically (no middleman needed)

> **Simple analogy:** A vending machine. You put in money, you get a snack. No human needed.

---

## The Unstable IDE

Open the **Unstable Editor** from your dashboard. You'll see:

- **Left panel:** Code editor (where you write Solidity)
- **Right panel:** Console (output and deployed contracts)
- **Bottom panel:** Terminal

---

## Your First Contract

Copy this code into the editor:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract HelloWorld {
    string public greeting = "Hello, World!";

    function setGreeting(string memory _greeting) public {
        greeting = _greeting;
    }
}
```

### What does this do?

- `contract HelloWorld` — Creates a new contract named HelloWorld
- `string public greeting` — A text variable anyone can read
- `setGreeting` — A function to update the greeting

---

## Step 1: Compile

1. Click the **Compile** button (or press Ctrl+S)
2. Watch the console for "Compiled successfully"
3. If errors appear, check your code for typos

---

## Step 2: Deploy

1. Click the **Deploy** button in the left panel
2. MetaMask will pop up asking to confirm
3. Click "Confirm" (this uses test ETH—it's free!)

---

## Step 3: Verify

Look at the right panel. You should see:

```
Deployed Contracts:
- HelloWorld at 0x7a2...f3
```

**Congratulations!** Your contract is live on the blockchain.

---

## Interact with Your Contract

In the right panel, under your deployed contract:

1. Click `greeting` — It returns "Hello, World!"
2. Try `setGreeting` — Enter "Unstable is awesome!"
3. Click `greeting` again — It updated!

---

## Practice

Try modifying the contract:

```solidity
contract StudentInfo {
    string public name;
    uint public age;

    function setInfo(string memory _name, uint _age) public {
        name = _name;
        age = _age;
    }
}
```

Deploy it and set your own name and age.

---

## Discussion Questions

1. What happens if you close the browser? Is the contract still there?
2. Why can't anyone delete your contract once deployed?
3. What would happen if you deployed the same contract twice?

---

## Wrap-Up

**Key takeaways:**
- Smart contracts are programs that run on the blockchain
- Solidity is the language used to write them
- Deployment makes your code live and permanent

**Next lesson:** Learn how to read and write data to contracts!

---

*Teacher notes: This is the "wow" moment for most students. Give them time to experiment with the editor.*