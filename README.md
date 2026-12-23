# Assignment4_Blockchain
A Solidity smart contract to add, update and retrieve student records, built and tested on Remix IDE.

# Student Management Smart Contract

A simple Solidity contract that stores student records (ID, name, age and department).

## Functions
- `addStudent`: adds a new student and rejects duplicate IDs
- `updateStudent`: updates an existing student's data
- `getStudent`: returns a student's details

Updating or retrieving a student that does not exist gives an error.

## How to Run
1. Open `StudentManagement.sol` in Remix IDE.
2. Compile with Solidity 0.8.x.
3. Deploy using Remix VM and test the functions.
