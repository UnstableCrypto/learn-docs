# Lesson 5: Build a dApp

## Goal

Students will build a simple decentralized application (dApp) that connects a frontend to their smart contract.

**Time:** 60 minutes

---

## What Is a dApp?

A **dApp** (decentralized app) is like a regular website, but:
- Instead of a server, it talks to a smart contract
- Instead of a database, it reads from the blockchain
- Users connect with their wallet instead of a username/password

**Parts of a dApp:**
1. **Smart contract** — The backend (what we built in Lesson 2)
2. **Frontend** — The user interface (HTML/JS)
3. **Connection** — Web3 library that links the two

---

## The Smart Contract

Here's what we'll connect to:

```solidity
pragma solidity ^0.8.0;

contract TodoList {
    struct Task {
        string content;
        bool completed;
    }

    Task[] public tasks;

    event TaskCreated(uint256 id, string content);
    event TaskCompleted(uint256 id);

    function createTask(string memory _content) public {
        tasks.push(Task(_content, false));
        emit TaskCreated(tasks.length - 1, _content);
    }

    function toggleTask(uint256 _id) public {
        require(_id < tasks.length, "Task does not exist");
        tasks[_id].completed = !tasks[_id].completed;
        emit TaskCompleted(_id);
    }

    function getTaskCount() public view returns (uint256) {
        return tasks.length;
    }
}
```

Deploy this in Unstable and copy the **contract address**.

---

## The Frontend

Create a simple HTML file:

```html
<!DOCTYPE html>
<html>
<head>
    <title>My Todo dApp</title>
    <script src="https://unstablecrypto.xyz/web3.js"></script>
    <style>
        body { background: #0a0a0a; color: #e8ff47; font-family: monospace; padding: 20px; }
        button { background: #e8ff47; color: #0a0a0a; border: none; padding: 10px 20px; cursor: pointer; }
        input { padding: 10px; border: 1px solid #e8ff47; background: #0a0a0a; color: #e8ff47; }
        .task { padding: 10px; border: 1px solid #333; margin: 5px 0; }
    </style>
</head>
<body>
    <h1>TODO LIST</h1>
    <input type="text" id="taskInput" placeholder="Enter task...">
    <button onclick="addTask()">Add Task</button>
    <div id="taskList"></div>

    <script>
        const CONTRACT_ADDRESS = "YOUR_CONTRACT_ADDRESS_HERE";
        const CONTRACT_ABI = [/* Paste ABI from Unstable */];

        let web3;
        let contract;

        async function init() {
            if (typeof window.ethereum !== 'undefined') {
                web3 = new Web3(window.ethereum);
                await window.ethereum.enable();
                contract = new web3.eth.Contract(CONTRACT_ABI, CONTRACT_ADDRESS);
                loadTasks();
            }
        }

        async function addTask() {
            const input = document.getElementById('taskInput');
            await contract.methods.createTask(input.value).send({ from: (await web3.eth.getAccounts())[0] });
            input.value = '';
            loadTasks();
        }

        async function loadTasks() {
            const count = await contract.methods.getTaskCount().call();
            const list = document.getElementById('taskList');
            list.innerHTML = '';
            for (let i = 0; i < count; i++) {
                const task = await contract.methods.tasks(i).call();
                list.innerHTML += `<div class="task">${i}: ${task.content} [${task.completed ? '✓' : ' ' }]</div>`;
            }
        }

        init();
    </script>
</body>
</html>
```

---

## Connect It

1. Replace `YOUR_CONTRACT_ADDRESS_HERE` with your deployed address
2. Go to Unstable, click "Export ABI" and copy the JSON
3. Replace `/* Paste ABI from Unstable */` with that JSON
4. Open the HTML file in a browser
5. Connect MetaMask when prompted

---

## What Students Built

A fully functional dApp that:
- Stores tasks on the blockchain (no server needed)
- Anyone can add tasks
- Tasks persist forever
- Can be used by anyone with a wallet

---

## Challenge Ideas

1. **Add delete:** Add a function to remove tasks
2. **Add timestamps:** Store when each task was created
3. **Add owner-only:** Only let the deployer delete tasks

---

## Wrap-Up

**Key takeaways:**
- dApps = frontend + smart contract
- The frontend calls contract functions using Web3
- Anyone with a wallet can interact with your dApp

**Next steps:**
- Explore more complex dApps
- Try building on other networks
- Join the Unstable developer community!

---

*Teacher notes: This is the culminating project. Give students time to customize their dApps and present them to the class.*