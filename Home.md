# Welcome to PocketTRC20's wiki!

### PocketTRC20 is a simple TRON blockchain explorer which is used to get details of crypto transactions in the TRC20 network. It uses the official [TRON API](https://tronscan.org/#/) for scanning transactions.

- [Installation](#installation)
- [Getting started](#getting-started)
    - [Using PocketTRC20 as a console program](#using-pockettrc20-as-a-console-program)
    - [Using PocketTRC20 as a Python module](#using-pockettrc20-as-a-console-program)

## Installation
*Note: you need to have Python 3.x to be installed in your system first.*

As PocketTRC20 is available on PyPI, you can install it using this command:

`pip3 install PocketTRC20`

## Getting started:
### Using PocketTRC20 as a console program

`ptrc20` has 2 options:
- --hash
- --info

Start transaction scanning:

`ptrc20 --hash transaction_hash_here`

You should replace '*transaction_hash_here*' with a real TRC20 transaction hash. If you want to try how it works, you can copy any TRC20 transaction hash from the official [TRONSCAN](https://tronscan.org/#/) website.

Here're some examples of how it works:

### Using PocketTRC20 as a Python module