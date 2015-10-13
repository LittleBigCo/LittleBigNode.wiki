## newAddress
Returns a new address with a 4 digit pin

## changePin?address=\<address\>&oldPin=\<old\_pin\>&newPin=\<new\_pin\>
Changes the pin for a generated address.

## checkBalance?address=\<address\>
Checks the balance of the given address.

## pay?from=\<from\_address\>&to=\<to\_address\>&amount=\<amount\>&pin=\<pin\>
Transfers amount from from\_address to to\_address if pin matches the pin of from\_address

## getTransactions?limit=\<limit\>&start=\[start\]
gets all transactions with the maximum being \<limit\> and starting \[start\] into the list from the latest transaction

## getTransactionsAddress?address=\<address\>&limit=\<limit\>&start=\[start\]
same arguments as getTransactions, but omits any transactions that dont involve \<address\>


