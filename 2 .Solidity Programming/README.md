# Solidity Fundamentals

This document contains my notes on important Solidity concepts, including variables, functions, data types, arrays, data locations, control structures, and smart contract components.

## 1. State Variables

State variables are variables declared at the contract level that store data persistently on the blockchain.

Their values remain stored in the contract's state between function calls, unless they are changed by another transaction.

```solidity
contract Student {
    string public studentName = "Sadiq";
    uint256 public age = 20;
}
```

In this example, `studentName` and `age` are state variables because they are declared inside the contract but outside its functions.

---

## 2. Local Variables

Local variables are declared inside a function or a particular scope. They are used temporarily during function execution and are not stored permanently in contract storage.

```solidity
function calculateSum() public pure returns (uint256) {
    uint256 a = 10;
    uint256 b = 20;

    uint256 sum = a + b;
    return sum;
}
```

Here, `a`, `b`, and `sum` are local variables.

---

## 3. View

The `view` keyword is used for functions that can read existing contract state but cannot modify it.

A view function is useful when we want to retrieve stored information from a smart contract.

```solidity
uint256 public age = 20;

function getAge() public view returns (uint256) {
    return age;
}
```

The function reads the value of `age` but does not change it.

---

## 4. Pure

The `pure` keyword is used for functions that neither read the existing contract state nor modify it.

Pure functions generally perform calculations using their parameters or local variables.

```solidity
function add(uint256 a, uint256 b) public pure returns (uint256) {
    return a + b;
}
```

This function receives two values and returns their sum without accessing contract state.

---

## 5. Constructor

A constructor is a special function that executes only once when a smart contract is deployed.

It is commonly used to initialize state variables or set initial contract information.

```solidity
contract Student {
    string public studentName;

    constructor(string memory _name) {
        studentName = _name;
    }
}
```

When deploying this contract, we provide a name that is stored in the `studentName` state variable.

---

## 6. Integers

Integers are data types used to store whole numbers.

Solidity provides:

- `uint` / `uint256` — unsigned integers, which store non-negative numbers.
- `int` / `int256` — signed integers, which store both positive and negative numbers.

```solidity
uint256 public age = 20;
int256 public temperature = -5;
```

Unsigned integers cannot store negative values, while signed integers can.

---

## 7. Fixed-Size Arrays

A fixed-size array is an array whose length is defined when it is declared. Its length cannot be changed later.

```solidity
uint256[3] public numbers = [10, 20, 30];
```

This array can contain exactly three elements.

---

## 8. Dynamic Arrays

A dynamic array is an array whose length can change during contract execution.

Elements can be added or removed using array operations such as `push()` and `pop()`.

```solidity
uint256[] public numbers;

function addNumber(uint256 _number) public {
    numbers.push(_number);
}
```

The array can grow as new elements are added.

---

## 9. Byte Arrays

Bytes are used to represent and store binary data.

Solidity provides:

- `bytes1` to `bytes32` — fixed-size byte types.
- `bytes` — dynamically sized byte array.

```solidity
bytes3 public fixedBytes = 0x123456;
bytes public dynamicBytes = "Hello";
```

Fixed-size bytes have a defined length, whereas dynamic bytes can contain a variable number of bytes.

---

## 10. Loops

Loops are used to execute a block of code repeatedly based on a condition.

Solidity supports:

### For Loop

Used when we generally know the starting point and want to iterate based on a condition.

```solidity
for (uint256 i = 0; i < 5; i++) {
    // Code executes repeatedly
}
```

### While Loop

Executes repeatedly as long as the specified condition remains true.

```solidity
uint256 i = 0;

while (i < 5) {
    i++;
}
```

### Do-While Loop

Executes the code at least once before checking the condition.

```solidity
uint256 i = 0;

do {
    i++;
} while (i < 5);
```

---

## 11. If-Else

`if-else` statements are used to make decisions based on conditions.

```solidity
function checkAge(uint256 _age) public pure returns (string memory) {
    if (_age >= 18) {
        return "Adult";
    } else {
        return "Minor";
    }
}
```

The code executes different blocks depending on whether the condition is true or false.

---

## 12. Boolean

A Boolean is a data type that represents one of two values:

- `true`
- `false`

```solidity
bool public isActive = true;
bool public isCompleted = false;
```

Booleans are commonly used for conditions, status checks, permissions, and flags.

---

## 13. Struct (Structure)

A struct is a custom data type that allows us to group multiple variables of different data types into a single structure.

For example, instead of creating separate variables for every student's information, we can create a `Student` structure and reuse it.

```solidity
struct Student {
    string name;
    uint256 age;
    uint256 rollNumber;
}
```

We can create a student record using this structure:

```solidity
Student public student = Student("Sadiq", 20, 101);
```

Structs help organize related data and make smart contracts easier to manage.

---

## 14. Mapping

A mapping is a key-value data structure used to associate one value with another.

Mappings are commonly used to store and retrieve data using a key.

```solidity
mapping(address => uint256) public balances;
```

In this example:

- `address` is the key.
- `uint256` is the value.
- Each address can be associated with a balance.

We can update a balance using:

```solidity
function updateBalance(uint256 _amount) public {
    balances[msg.sender] = _amount;
}
```

Mappings are useful for storing user balances, ownership information, permissions, and other keyed data.

---

## 15. Storage

`storage` refers to the persistent data location used by smart contracts.

State variables are stored in contract storage, and their values remain available between transactions.

```solidity
uint256 public number = 10;
```

The variable `number` is a state variable and is stored persistently.

Storage changes generally require transactions and consume gas.

---

## 16. Memory

`memory` is a temporary data location used while functions are executing.

Data stored in memory is temporary and is not permanently saved to contract storage.

```solidity
function getMessage() public pure returns (string memory) {
    string memory message = "Hello Blockchain";
    return message;
}
```

Here, `message` is stored in memory and is used temporarily during function execution.

---

## 17. Global Variables

Global variables are built-in variables provided by Solidity that give information about the blockchain, current block, transaction, or function call.

Examples include:

| Global Variable | Description |
|---|---|
| `msg.sender` | Address of the immediate caller |
| `msg.value` | Amount of Ether sent with the call |
| `block.timestamp` | Timestamp of the current block |
| `block.number` | Current block number |
| `tx.origin` | Original transaction initiator |

These variables are useful for identifying users, checking transaction values, and accessing blockchain information.

---

## 18. Payable

`payable` is a function state mutability specifier or address type modifier that allows Ether to be received or handled.

A payable function can receive Ether when it is called with Ether attached to the transaction.

```solidity
function deposit() public payable {
    
}
```

The `payable` keyword allows this function to accept Ether.

For example, if a user sends Ether while calling `deposit()`, the Ether can be received by the contract.

---

## Conclusion

Solidity provides different data types, functions, variables, data locations, and control structures for developing smart contracts.

Understanding these fundamentals is important before moving toward more advanced topics such as contract deployment, token development, security, and decentralized applications.
