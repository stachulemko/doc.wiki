## Lost Update 
```
The lost update anomaly occurs when two transactions read the same table row, then one
of the transactions updates this row, and finally the other transaction updates the same
row without taking into account any changes made by the first transaction.
Suppose that two transactions are going to increase the balance of the same account by
$���. The first transaction reads the current value ($�,���), then the second transaction
reads the same value. The first transaction increases the balance (making it $�,���) and
writes the new value into the database. The second transaction does the same: it gets
$�,��� after increasing the balance and writes this value. As a result, the customer loses
$���.
```