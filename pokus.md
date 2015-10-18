# Transactional Firebase

[![Circle CI](https://circleci.com/gh/tomaskulich/firebase-transactions.svg?style=svg&circle-token=bd6366dee306c78c644fc6458085e673fe163723)](https://circleci.com/gh/tomaskulich/firebase-transactions)

Firebase with transaction? Real transactions with all the ACID goodness? Are you kidding me? Yup, a
little. Some things are hard to achieve within Firebase; however, there are quite strong guarantees
you got when using this.

## How does it work
Instead of directly manipulating Firebase, client 'submits' transaction. More precisely, client writes
transaction-descriptor-object into a specific Firebase 'directory'. The rest is done by server - it
reads the transaction object, perform whatever is necessary and finally, marks the transaction as
complete. It's your responsibility to 'teach' server how to perform individual transactions. This is
done by writing 'transaction handlers'. 

Example (from the tutorial): transaction-descriptor that describes transaction 'move X move from bank account of user A to bank account of user B' may be described such as:

    {
      type: "pay", 
      data: { 
        userFrom: <idUserFrom>, 
        userTo: <idUserTo>, 
        credit: <howMuchMoneyToTransfer>
      }
    } 

and the appropriate handler for the 'pay' type:

    const pay = ({read, set, push, abort, updateBy}, data) => {
      return updateBy(['user', data.userFrom, 'credit'], (c) => c - data.credit)
      .then(() => updateBy(['user', data.userTo, 'credit'], (c) => c + data.credit))
      .then(() => read(['user', data.userFrom, 'credit']))
      .then((credit) => {
        if (credit < 0) {
          abort('not enough funds')
        }
      })
    }



## ACID
What guarantees do you have when you write transaction-handler-code:
- Transaction is either performed fully, or none at all (Atomicity)
- While performing transaction A, transaction B can not read not-yet-committed writes of A. However,
  A can read it's own writes and got correct answers (Isolation)
- Once transaction is committed, it's definitely there (Durability)
- If transaction is aborted, none of it's writes will ever be visible
- Feel free to ensure any consistency invariants; if you find anything smelly, you can abort the transaction any time.

## Limitations

- Non-transactional part of the system may observe inconsistent state - i.e. if transaction makes 10
writes, theoretically it is possible to observe (only) some of these writes already applied. Note
however, that a) this can not happen only for non-transactional part of the system and b) even if transaction makes those 10 writes during 10 second interval, the inconsistent state will be
present for significantly less time

- When writing transaction handler, you may use only some set of Firebase operations, at the moment: read,
  set, update, push. You mustn't use ad-hoc querying of your database (for example, by orderByX)

## Benchmarks (poor mans)

based on randomized_complex test, we can process cca 50 transactions per second (each transaction
makes 6 read / write operations on average). Of course, if there are lot of conflicts, the speed
can decrease significantly.

## Some Q&A
Q: Do I really need this?
A: If you don't, good for you! However, from our experience, almost any 

Q: Inconsistent state here and there does not look as a justification for such additional complexity in my app.
A: I'd argue, that for larger projects this actually makes things easier. The main point is: 

Q: Why don't Firebase guys does not give their users such nice transactional behavior, if it is possible?
A: I don't get that either. My guess is, they are trying to promote no-server style of doing apps and this violates the vision - you have to have server that runs your transactions. 





## License

See LICENSE
