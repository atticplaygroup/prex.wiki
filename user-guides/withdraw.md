# Withdrawal

Following successful sales on Prex, sellers have the option to withdraw their earnings as Sui tokens, with potential support for additional currencies in the future. The design aims to prevent insolvency by ensuring sufficient funds are always available for withdrawals. This requires implementing atomic transactions and collecting fees to cover gas costs and any external charges.

Withdrawals are processed using collected priority fees. A withdrawal transaction is initiated only when the total priority fees collected surpass the gas costs involved. In practice, Prex operators may enforce a minimum priority fee requirement for withdrawals.

## Withdraw Process

The withdrawal process leverages the [idempotent](https://blocknews.com/sui-ecosystem-an-overview/) nature of Sui transactions. Transactions are sent repeatedly until they are successfully finalized.

> [!CAUTION]
>
> The gas budget of a dispatched transaction never changes.
>
> A transaction may be refused for an extended period if gas prices rise, preventing inclusion in a block. In such cases, Prex will continue retrying the same transaction until the gas price drops below the original level. And if it doesn't drop, the users may starve for a long time without receiving withdrawal.

When a user initiates a withdrawal request, the corresponding funds are locked. During this period, the user retains the option to cancel the withdrawal.

A scheduled task periodically checks the list of withdrawals in the waiting state, collecting priority fees from highest to lowest. If the collected priority fees exceed the estimated gas cost, the task processes the withdrawals by constructing a Sui transaction that sends funds to the designated addresses. Withdrawal addresses may differ from deposit addresses. Upon processing, the status changes to `processing` and the associated funds in Prex are burned.

If a periodic check of the blockchain confirms the transaction's success, the withdrawal status will be updated to `succeeded`.

To prevent unbounded database growth, transactions with a `succeeded` status are purged after a specified retention period.

### A withdraw example

Before withdrawal processing begins, the following records exist in the `withdrawals` and `processing_withdrawals` tables:

Table `withdrawals`:
| withdrawal_id | account_id | processing_withdrawal_id | priority_fee | ... |
|---|---|---|---|---|
| 101 | 5 | (null) | 3_000_000 | ... |
| 102 | 6 | 21 | 2_000_000 | ... |
| 103 | 3 | (null) | 1_000_000 | ... |

Table `processing_withdrawals`:
| processing_withdrawal_id | transaction_digest | withdrawal_status | total_priority_fee | ... |
|---|---|---|---|---|
| 21 | FooD1gest== | succeeded | 10_000_000 | ... |

When the user with `account_id` = 8 creates a withdrawal, Prex will insert a record in the `withdrawal` table:

Table `withdrawals`:
| withdrawal_id | account_id | processing_withdrawal_id | priority_fee | ... |
|---|---|---|---|---|
| 101 | 5 | (null) | 3_000_000 | ... |
| 102 | 6 | 21 | 2_000_000 | ... |
| 103 | 3 | (null) | 1_000_000 | ... |
| **104** | **8** | **(null)** | **1_500_000** | ... |

After some time, a batch processing is triggered with a `limit` of 2, selecting the top 2 pending withdrawals ranked by `priority_fee`. In this case, withdrawals 101 and 104 are selected. The summed `priority_fee` also serves as the gas budget and is compared to the current gas price. If smaller, the process is rejected because Prex would incur a loss. If larger or equal, Prex creates a new processing withdrawal in the `processing_withdrawals` table.

Table `withdrawals`:
| withdrawal_id | account_id | processing_withdrawal_id | priority_fee | ... |
|---|---|---|---|---|
| 101 | 5 | **22** | 3_000_000 | ... |
| 102 | 6 | 21 | 2_000_000 | ... |
| 103 | 3 | (null) | 1_000_000 | ... |
| 104 | 8 | **22** | 1_500_000 | ... |

Table `processing_withdrawals`:
| processing_withdrawal_id | transaction_digest | withdrawal_status | total_priority_fee | ... |
|---|---|---|---|---|
| 21 | FooD1gest== | succeeded | 10_000_000 | ... |
| **22** | **Bardi9eSt==** | **processing** | **4_500_000** | ... |

After the transaction digest `Bardi9eSt==` is confirmed on-chain, the operator can periodically trigger the `BatchMarkWithdraws` API to set `processing` withdrawals to `succeeded` state.

Table `processing_withdrawals`:
| processing_withdrawal_id | transaction_digest | withdrawal_status | total_priority_fee | ... |
|---|---|---|---|---|
| 21 | FooD1gest== | succeeded | 10_000_000 | ... |
| 22 | Bardi9eSt== | **succeeded** | 4_500_000 | ... |

Finally the operator can clean up old transactions by deleting them from the `processing_withdrawals` table, which will cascade delete the corresponding entries in the `withdrawals` table.

Table `withdrawals`:
| withdrawal_id | account_id | processing_withdrawal_id | priority_fee | ... |
|---|---|---|---|---|
| 103 | 3 | (null) | 1_000_000 | ... |

Table `processing_withdrawals`:
| processing_withdrawal_id | transaction_digest | withdrawal_status | total_priority_fee | ... |
|---|---|---|---|---|
