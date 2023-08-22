# Welcome to PocketTRC20's wiki!

## Description
PocketTRC20 is a simple TRON blockchain explorer which is used to get details of crypto transactions in the TRC20 network. It uses the official [TRON API](https://tronscan.org/#/) for scanning transactions.

- [Installation](#installation)
- [Getting started](#getting-started)
    - [Using PocketTRC20 as a console program](#using-pockettrc20-as-a-console-program)
    - [Using PocketTRC20 as a Python module](#using-pockettrc20-as-a-console-program)

## Installation
*Note: you need to have Python 3.x to be installed in your system first.*

`pip3 install PocketTRC20`

## Getting started:
### Using PocketTRC20 as a console program

`ptrc20` **has 2 options:**
- --hash
- --info

**Start transaction scanner:**<br>
`ptrc20 --hash transaction_hash_here`

You should replace '*transaction_hash_here*' with a real TRC20 transaction hash. If you want to try how it works, you can copy any TRC20 transaction hash from the official [TRONSCAN](https://tronscan.org/#/) website.

**Here're some examples of how it works:**<br>
<p>
  <img src="https://github.com/codelao/PocketTRC20/blob/main/Images/ptrc20-details1.png" width="50%">
  <img src="https://github.com/codelao/PocketTRC20/blob/main/Images/ptrc20-details2.png" width="50%">
  <img src="https://github.com/codelao/PocketTRC20/blob/main/Images/ptrc20-info.png" width="50%">
</p>

### Using PocketTRC20 as a Python module
`PocketTRC20` **has 3 functions:**
- transaction()
- status()
- amount()

**Getting full details of transaction:**<br>
`PocketTRC20.transaction('transaction_hash_here')`

**Getting status of transaction:**<br>
`PocketTRC20.status('transaction_hash_here')`

**Getting amount of transaction:**<br>
`PocketTRC20.amount('transaction_hash_here')`

You should replace '*transaction_hash_here*' with a real TRC20 transaction hash. If you want to try how it works, you can copy any TRC20 transaction hash from the official [TRONSCAN](https://tronscan.org/#/) website.

**Here're some examples of how it works:**<br>
```
import PocketTRC20

details = PocketTRC20.transaction('943feaef99c1dc3176f329c336bd57d0228558b0e9811c4cf056e371e0ab7622')
print(details)
```

**Output:**<br>
*{'Status': 'SUCCESS', 'From': 'TAzsQ9Gx8eqFNFSKbeXrbi45CuVPHzA8wr', 'To': 'TV4ME4B3ADMdMU1XQ81oUKM7QvFaTJSzRf', 'Amount': '3630 USDT'}*

---

```
import PocketTRC20

status = PocketTRC20.status('943feaef99c1dc3176f329c336bd57d0228558b0e9811c4cf056e371e0ab7622')
print(status)
```

**Output:**<br>
*SUCCESS*

---

```
import PocketTRC20

amount = PocketTRC20.amount('943feaef99c1dc3176f329c336bd57d0228558b0e9811c4cf056e371e0ab7622')
print(amount)
```

**Output:**<br>
*3630 USDT*

**You can use** `hide=True` **argument if you want to get amount as integer:**<br>
```
import PocketTRC20

int_amount = PocketTRC20.amount('943feaef99c1dc3176f329c336bd57d0228558b0e9811c4cf056e371e0ab7622', hide=True)
print(int_amount)
```

**Output:**<br>
*3630*

---

```
import PocketTRC20

expected_amount = 4000
transaction_amount = PocketTRC20.amount('943feaef99c1dc3176f329c336bd57d0228558b0e9811c4cf056e371e0ab7622', hide=True)

if expected_amount == transaction_amount:
  print('Success!')
else:
  print(
    'You have sent: ' + str(transaction_amount) + 
    '\nExpected: ' + str(expected_amount) + 
    '\nMissing tokens: ' + str(expected_amount - transaction_amount)
  )
```

**Output:**<br>
*You have sent: 3630*<br>
*Expected: 4000*<br>
*Missing tokens: 370*
