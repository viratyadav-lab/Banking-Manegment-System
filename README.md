<div align="center">
  
# Banking Management System

![Language](https://img.shields.io/badge/Language-C-A8B9CC?style=flat-square&logo=c&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](https://opensource.org/license/mit)
![Dependencies](https://img.shields.io/badge/Dependencies-None-brightgreen?style=flat-square)
![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square)

---

</div>

A lightweight, menu-driven console banking application written in standard C. Built with zero external dependencies (`<stdio.h>` only), it demonstrates core C fundamentals like functions, pointers, arrays, input validation, and in memory state management through everyday banking operations.

## Features

- **Account Creation** - Registers a single account with a holder name (up to 19 characters), numeric account number, and an initial balance of `0.00`.
- **Account Details & Balance Inquiry** - Displays the account holder's name, account number, and current balance.
- **Deposits & Withdrawals** - Validates positive amounts, rejects withdrawals exceeding the current balance, and updates the balance immediately.
- **Account Name Updates** - Modifies the stored account holder name in place.
- **Transaction History** - Logs every deposit and withdrawal in memory (up to `10,000` entries) and prints them in chronological order.
- **Input Guarding** - Clears invalid non-numeric menu entries and restricts operations until an account has been created.

## Quick Start

### Prerequisites

- A C compiler such as `gcc` or `clang`
- Standard C library (`<stdio.h>`)

### Build & Run

```bash
git clone https://github.com/viratyadav-lab/Banking-Manegment-System.git
cd Banking-Manegment-System
gcc createaccount.c -o banking
```

**Linux / macOS**

```bash
./banking
```

**Windows**

```bash
banking.exe
```

> The compiled binary name `banking` is already listed in [`.gitignore`](https://github.com/viratyadav-lab/Banking-Manegment-System/blob/main/.gitignore).

## Usage

Launching the program opens an interactive loop with eight menu options mapped directly to the functions in [`createaccount.c`](https://github.com/viratyadav-lab/Banking-Manegment-System/blob/main/createaccount.c):

| Choice | Operation | Function | Behavior |
| :--- | :--- | :--- | :--- |
| `1` | Create Account | `createaccount()` | Captures holder name and account number; blocks duplicate account creation. |
| `2` | Display Account Details | `displayaccountdetails()` | Prints holder name, account number, and balance formatted to 2 decimal places. |
| `3` | Deposit Money | `depositmoney()` | Adds a positive amount to the balance and records the deposit (`type = 1`). |
| `4` | Withdraw Money | `withdrawmoney()` | Validates numeric input, positive amount, and sufficient balance; records withdrawal (`type = 2`). |
| `5` | Check Balance | `checkbalance()` | Prints the current account balance. |
| `6` | Update Account Details | `updateaccountdetails()` | Updates the account holder's name (`char st[20]`). |
| `7` | Transaction History | `transactionhistory()` | Lists all recorded deposits and withdrawals for the current session. |
| `8` | Exit | `main()` | Exits the program cleanly. |

### Sample Session

```text
1. Create account
2. Display Account Details
3. Deposit Money
4. Withdraw Money
5. Check balance
6. Update Account Details
7. Transaction History
8. Exit
Enter Your Choice
1
Please Enter The Name Of The Account Holder: John Doe
Please Enter Your Account Number: 1001
Account created successfully
Account Holder name = John Doe
Account Number = 1001
Account Balance = 0.000000
```

## Project Structure

```text
Banking-Manegment-System/
├── createaccount.c   # Complete source code (246 lines)
├── createaccount     # Precompiled binary executable
├── .gitignore        # Ignores build outputs (banking, *.o, *.dSYM/) and IDE/OS files
├── LICENSE           # MIT License
└── README.md         # Project documentation
```

## Architecture & State Model

All state lives in memory for the duration of the process inside [`createaccount.c`](https://github.com/viratyadav-lab/Banking-Manegment-System/blob/main/createaccount.c):

| Component | Storage | Scope & Notes |
| :--- | :--- | :--- |
| Account Balance | `double balance` (passed via `double *a`) | Local to `main()`, initialized to `0.0` |
| Account Holder Name | `char st[20]` | Local to `main()`, max 19 characters + `\0` |
| Account Number | `int z` (passed via `int *pt`) | Local to `main()`, initialized to `0` |
| Account Status Flag | `int accountCreated` | Global flag (`0` = none, `1` = created) |
| Transaction Log | `double transactions[10000]` & `int transactionType[10000]` | Parallel global arrays (`1` = deposit, `2` = withdrawal), tracked by `transactionCount` |

## Known Limitations

- **No Persistence** — Account data and transaction history are stored in RAM only and are lost on exit.
- **Single Account** — Only one account can exist per session.
- **Fixed Buffers** — Holder names are capped at 19 characters and transaction logs at `10,000` entries.

## License

This project is licensed under the [MIT License](https://opensource.org/license/mit).
