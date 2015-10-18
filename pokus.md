# Transactional Firebase

[![Circle CI](https://circleci.com/gh/tomaskulich/firebase-transactions.svg?style=svg&circle-token=bd6366dee306c78c644fc6458085e673fe163723)](https://circleci.com/gh/tomaskulich/firebase-transactions)

Firebase with transaction? Real transactions with all the ACID goodness? Are you kidding me? Yup, a
little. Some things are hard to achieve within Firebase; however, there are quite strong guarantees
you got when using this.

## Rationale
Firebase is doing great job in some aspects; but as Rich Hickey said: not everything is awesome.

#### No proper transactions
Ladies and gentlemen, say hello to the really old problem that relational-database old-fashioned guys use to scare NoSQL cool-kids for almost an decade: transferring funds. 

John want to transfer 10 bucks to Emily: we have to subtract 10 bucks from his account and add 10 bucks to Emily's. 

As easy as this may sound, there are several issues to think of: 
- What if John does not have enough funds on his account?
- What if John has enough funds on his account but tries to double-spend them (i.e. he transfers the money to Alice in the very moment as he transfer them to Emily)
- What if Emily's account got closed (or, she close the account at the very same moment when the transfer happens)
- What if the client lose his internet connection in the middle of this whole operation?

Managing all this complexity, is far from easy; and it is only simple transfer-funds what we are talking about! If only we have some transactional mechanism, that would allow us to focus only on the business logic and solve all those ugly corner cases for us!

#### No way how to validate more complex operations
Let's talk about the transfer-funds example a little more. Even if we somehow ignore non-transactional problems, far bigger problem exists! How do you set-up validation rules such that John can transfer funds to Emily? 

Normally, you'd expect John being able to read (and maybe under some circumstances, modify) his own account. Definitely, he shouldn't be able neither read nor write to other users accounts. But, then how can he actually transfer the funds? 

This is not a subtle issue; it's HUGE! You may spend months by happy hacking with Firebase and just a few days before initial release of your cool app, you may find out there is literally NO WAY how to secure the damn thing! 

## How does Firebase-Transactions work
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

    const payHandler = ({read, set, push, abort, updateBy}, data) => {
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
A: If you don't, good for you! However, from our experience, almost any no-hello-world needs some features of this. Only question is, whether to use this library, or do something yourself.

Q: In the beginning, you said that validations are even bigger problem, than achieving transactional behavior. How do I do validations when using Firebase-Transactions?
A: First, 'transaction' collection (i.e. those place, where clients pushes transactions) should be 'push only': clients shouldn't be able read or modify submitted transactions. Second, 'userId' attribute should be present in all transactions clients are submitting; you should also validate, that presented 'userId' matched with the user, who is authenticated in Firebase (this can be achieved easily). Finally, once you have proper userId in the transaction data, all you have to do is to write the transaction handler properly; if user tries to do something not-allowed, just abort the transaction.

Q: Isn't all of this against Firebase principles? Don't you lose all of the Firebase features, when doing this?
A: First, let me tell you about what you don't lose: First, all the reading logic stays the same. Also, writing to fields that are not-business-critical, say, user's profile may be managed in a traditional way. It is only business-critical fields that have to be updated with this system. When you transactionally update such field, you lose the optimistic updates: Firebase client won't know about the change until the full roundtrip (transaction submission, performing transaction on the server, updates get back to the client) is completed. In my opinion, that's not huge.

Q: Rate 50 transactions / second sounds nice, but what if someone DDOSses me by submitting transactions in a higher rate?
A: If this happens, it's easy to tweak the system in a following way: Transactions gets submitted to the server using server's API; no client is able to write to 'transaction' collection directly. When this is so, you may easily limit the requests rate.
 
Q: Why don't Firebase guys does not give their users such nice transactional behavior, if it is possible?
A: I don't get that either. My guess is, they are trying to promote no-server style of doing apps and this violates the vision - you have to have server that runs your transactions. Since I don't see this as a burden, I'm happy with this solution.


## License

See LICENSE