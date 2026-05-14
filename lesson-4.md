# Lesson 4: Events & Debugging

## Goal

Students will learn to use events for tracking contract activity and troubleshoot common errors.

**Time:** 45 minutes

---

## What Are Events?

Events are like **journal entries** on the blockchain. When a contract emits an event, it logs data that:

- Anyone can look back and see
- Stays forever (immutable)
- Is cheaper than storing data in variables

> **Analogy:** Events are like a ship's log. The ship (contract) moves on, but the log (events) stays for anyone to review.

---

## Adding Events to a Contract

```solidity
pragma solidity ^0.8.0;

contract Counter {
    uint256 public count;

    event CountUpdated(uint256 newCount, address updatedBy);

    function increment() public {
        count += 1;
        emit CountUpdated(count, msg.sender);
    }

    function decrement() public {
        require(count > 0, "Count cannot go negative");
        count -= 1;
        emit CountUpdated(count, msg.sender);
    }
}
```

### Key parts:
- `event CountUpdated(...)` — Declares the event
- `emit CountUpdated(...)` — Fires the event

---

## Deploy and Test

1. Deploy the Counter contract
2. Click `increment()` a few times
3. Check the **Events** panel in Unstable—you'll see:
   - Each time increment was called
   - What the new count was
   - Who called it (your address)

---

## Debugging: Finding Problems

### Common Errors

| Error | Meaning | Fix |
|-------|---------|-----|
| "Out of gas" | Transaction ran out of energy | Increase gas limit |
| "Execution reverted" | Contract rejected the call | Check require statements |
| "Insufficient balance" | Not enough ETH for gas | Get more test ETH |

### Using Events to Debug

When something goes wrong:

1. Add an event to log what's happening
2. Re-deploy
3. Trigger the action
4. Check the events to see what values were passed

---

## Practice: Event Logger

Build a contract that tracks when someone deposits money:

```solidity
contract Bank {
    mapping(address => uint256) public balances;

    event Deposit(address user, uint256 amount);
    event Withdrawal(address user, uint256 amount);

    function deposit() public payable {
        balances[msg.sender] += msg.value;
        emit Deposit(msg.sender, msg.value);
    }

    function withdraw(uint256 _amount) public {
        require(balances[msg.sender] >= _amount, "Not enough balance");
        balances[msg.sender] -= _amount;
        payable(msg.sender).transfer(_amount);
        emit Withdrawal(msg.sender, _amount);
    }
}
```

Test it and watch the events fire!

---

## Discussion Questions

1. Why would you use events instead of storing data in variables?
2. Can events be deleted or modified after they're emitted?
3. How could you use events to build a notification system?

---

## Wrap-Up

**Key takeaways:**
- Events log activity permanently on the blockchain
- Events are cheaper than storage
- Use events to debug and track what's happening in your contracts

**Next lesson:** Put it all together—build a complete dApp!

---

*Teacher notes: Encourage students to think of events like a transaction history in a bank app.*