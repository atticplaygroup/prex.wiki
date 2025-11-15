# Prex

## What is Prex

Prex (PAID Request EXchange) is the central exchanges for [PAID (Permissionless Autonomous Incentivized Decoupled)](./paid-service) services.
You buy tokens from Prex and spend them on each PAID service instances.
It functions like Stripe or any payment broker but designed to be [PAID]((./paid-service)) and performant.

PAID in one sentence is:

- **P**ermissionless: You create arbitrary number of deposible accounts by and only by depositing money.
- **A**utonomous: The program runs in the wild on its own, defending itself against abuses.
- **I**centivized: Every (ab)use pays the provider a price.
- **D**ecoupled: Smoothly switches among downstream / upstream instances to reduce dependency on single entities.

And yes, it is performant, at the cost of security (centralization) if you compare it with blockchains, to act as a cache layer for secure (decentralized) ones. Decoupled property further encourages small providers to compete with lower prices and accumulate reputation.

It aims to provide an alternative or complementary monetization framework to Advertisements for modern Internet business. See more on the motivation in the [documentation](./paid-service#motivation).

### Example usage

The following diagram shows an example on what happens when a user watches a video stored in [Pkv](https://github.com/atticplaygroup/pkv), a PAID service for key-value storage, assuming she already knows the cid (bafyfoo...) of it.

```mermaid
sequenceDiagram
actor User
participant User Agent
participant Prex
participant Storage (Pkv)
participant Index (Pkv)
participant Content Proposer
Content Proposer->>Storage (Pkv):Update video with cid bafyfoo...
Storage (Pkv)->>Prex:I as peerStoreBar sell tokens.
User->>User Agent:Monthly budget $10.
User Agent->>Index (Pkv):Who serves bafyfoo...?
Index (Pkv)->>User Agent:"[peerStoreBar, peerStoreBaz]"
User Agent->>Storage (Pkv):Hi peerStoreBar I want bafyfoo...
Storage (Pkv)->>User Agent:I serve them but please pay at prexBaz first
User Agent->>Prex:Deposit $1 for 3 days.
User Agent->>Prex:I want 10 million units by peerStoreBar.
Prex->>User Agent:Session creation token and remaining balance is $0.9
User Agent->>Storage (Pkv):Session creation token
Storage (Pkv)->>User Agent:Your session is activated with 10 million units.
User Agent->>Storage (Pkv):Download bafyfoo.
Storage (Pkv)->>User Agent:Here it is and your remaining balance is 9.8 million units.
User Agent->>User Agent:Verify content multihash.
User Agent->>User:Play the video.
```

## Live demo

(TODO)

## Further reading

- Read the [getting-started guide](./getting-started) for an example usage of PAID services for storing and fetching data.
- Read about [the motivation behind PAID services](./paid-service).
- Compare PAID services [with related technologies](./design-decisions).
