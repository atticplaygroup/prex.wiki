# Overview

This section outlines the design and application of each component within the Prex system. It explains how PAID services realize their advertised attributes of being permissionless, autonomous, incentivized, and decoupled. Specifically, it details

- how [account](account-and-deposit.md) registration both with and without initial deposits, and the account lifecycle,
- how service providers earn revenue and perform [withdrawals](withdraw.md),
- how [commonly used services](common-services.md) interact to build diverse applications on top of a common infrastructure,
- how to use [user agents](user-agent.md) to manage instance routing,
- and finally how [Byzantine Faults](byzantine-faults.md) can happen and their impacts.

## Database Tables

| Table | Description |
| - | - |
| accounts  | Active accounts haven't expired. |
| deposits  | Nullifiers for spent Sui transaction digests. |
| withdraws | Track withdrawals status changes. |

## Example Scenario

See the [getting-started guide](../overview/getting-started.md) for an example scenario to retrieve a file via PAID services.
