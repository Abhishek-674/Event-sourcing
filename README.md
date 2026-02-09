# Event-sourcing

# 🔹 1. How Data / State is Stored WITHOUT Event Sourcing
- Traditional (CRUD-Based) Data Storage

- We store only the current state

- Old changes are overwritten

- Database contains the latest snapshot

- example in bank account : suppose there is table storing userid , balance
- When someone deposit money or credit money  changes:

Balance is updated

Previous values are lost
# 🔹 Problem with single state :

- AccountCreated(account_id=A101, balance=10000)
```json MoneyDeposited(amount=5000)
MoneyWithdrawn(amount=2000)
MoneyWithdrawn(amount=3000)
MoneyCredited(amount=2000)
```

Now while updating the db, db crashes so when we restart we get the previous value but what if money has already deposited,so consumeer will consume wrong data , inconsistency
so we use event sourcing
No History

- Cannot see how balance reached 3000

- No audit trail

# 🔹 Event sourcing

Event Sourcing means:

- Store every change as an event, not the final state.

- Events are append-only

- Events are the source of truth

- Current state is derived from events(by terating through all the events and getting the current state)

  ## 🔹How Data is Stored WITH Event Sourcing

  - Whenever any event occurs we first write that event inside the event store and then we perform the operation, so the list of event is always mentained
  - Whenever we want the current state we go through that event store and gets the current state so even if something went wrong we can correct it by going through the events

# 🔹Problem with Event Sourcing (Performance Issue)
Problem: Too Many Events

If an account has millions of events:
```json
AccountCreated
MoneyDeposited
MoneyWithdrawn
MoneyDeposited
...
(1 million events)

```
❌ Replaying all events every time is slow

## what is hydration
-  using events to reconstruct  the current state
# 🔹 6. Improving Efficiency Using Caching (Snapshots)
Solution: Snapshots (Caching State)

- Periodically(after let say evry 1 yr ) store take the snapshot of balance and userid and when someone ask balance start from this snaphot rather than iteratoring for last yr also

- Do NOT replay from the beginning every time
