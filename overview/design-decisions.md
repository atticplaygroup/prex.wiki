# Design Decisions

## Federation vs Cloud-based

As [previously discussed](./paid-service#autonomous), a cloud-based solution is preferred because it doesn't require operators to have a full stack of skills and facilitates easy service switching.

## PAID vs dApps

PAID services can be considered decentralized applications (dApps) but without consensus mechanisms. Consensus is costly and essential when handling valuable assets to prevent potentially significant losses. However, in PAID services, user agents minimize the amount of deposits held within any Prex instance. This helps control the potential financial loss in case of default.

Traders using Prex instances, however, are encouraged to withdraw funds frequently and consider the risk of the Prex instance defaulting.

## Disallow bots or allow

As mentioned the [Permissionless](./paid-service#permissionless) section, PAID services don't require human verification to defend against Sybil attacks because all operations involve payment.

## Disallow token resale or allow

It is preferable to permit the resale of access tokens by traders. They can contribute to price stabilization while ensuring the revenue of service providers, fostering a healthy [market](./paid-service#incentivized) for all involved parties. For example, a scalper will help stablize the price of pkv storage by releasing the occupied space and return money to its account inside Prex. This logic can be implemented in the future.

Denial-of-service attacks are possible if a trader accumulates a significant quantity of access tokens. However, in this scenario, the attacker incurs a substantial financial cost.

## Disallow Get and List methods or allow when unauthenticated

The aim is to permit spam only if it is commercially supported. However, certain basic operations, such as Get and List methods, can be efficiently implemented with caching to enhance service discoverability. Prex Operators has the freedom to allow these operations without authentication.

## Free or Paid service

Traditionally, online services have been offered at no cost. Over time, this model has led to the emergence of large, dominant entities that impede scalability. An alternative is to treat online services as essential utilities, funded through a subscription model similar to electricity or water. This could lead to a more sustainable and cost-effective system than the current free, ad-supported internet.

## Manage virtual services inside or outside Prex

Initially we had an API to register virtual services, and buyers will submit limited order bids anchored to some virtual service. Sellers submit ask prices for their instances. It has the advantage for information aggregation because the buyer will always get the lowest priced instance. However this also makes it complex for Prex to handle different qualities of instances, as well as the registration process of virtual services. Instead, we offload this respobsibility to indexes and user agents, to maintain the reputation of services. All tokens of a single entity are of the same value. Prex does not handle different prices of different services provided by the same service provider. The service provider also has the freedom to dynamically control the price locally inside their service for all functionalities they provide, rather than submitting ask orders to Prex instances.

## Manage service information like reputations on device or get aggregation results from indexes

Managing information on device can be less dependent on a single index provider. But will often be less efficient, lacking the information from peers. However fully trusting a single provider will be subject to its manipulation to bias towards its own profit for advertisements. We may strike a balance by selecting indexes on device and aggregate their results based on how much we trust them. The user (or recommender) may also tune the weights of trust based on the user experience.
