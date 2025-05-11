# Quota

Quota, also known as access tokens, is the primary commodity traded within Prex exchanges. External services, those that are not part of Prex itself, require purchasing quota from a Prex exchange or, alternatively, through an over-the-counter (OTC) exchange. This quota is referred to as sold quota.

However, the process of matching orders when purchasing in a limit-order format is computationally demanding. Moreover, this process also requires protection via access tokens, leading to a circular dependency: to engage in matching orders, sold quota is essential, but the act of matching orders is also the source of sold quota.

## Internal Free and Sold Quota

The solution involves introducing free quota for initial bootstrapping. Each account registered within Prex is granted the ability to obtain (purchase for $0 and claim) free quota tokens. Free quota can only be used to acquire sold quota. To safeguard the service, free quota is issued at a restricted rate, for example, approximately one per minute.

Sold quota on the other hand can be used to invoke any RPC within Prex. Different methods can require varying amounts of quota (TODO).

This approach is compatible with commercial gateways like Azure's [`rate-limit-by-key`](https://learn.microsoft.com/en-us/azure/api-management/rate-limit-by-key-policy). Quota tokens are also JWT tokens, which can be processed by commercial gateways.

## Quota for External Services

Within Prex, the first step is to acquire quota by [matching](./order-matching.md#match-orders) orders from the `active_orders` table. Subsequently, one must [claim](./order-matching.md#claim-tokens-from-orders) them to request Prex to sign and issue JWT tokens. Finally, the quota is revealed to its intended external service and activated. The JWT token will then be consumed, and the target service will begin tracking quota usage. The activation process may be skipped, with the token being automatically activated upon its first use.

Quota intended for services outside of Prex are simply classified as sold quota. They do not require the bootstrapping process using complimentary quota, as this is handled within Prex instances.

## Adaptive Management

As noted in the [administrator section](./admin.md#maintain-free-and-sold-quota), Prex operators must oversee the distribution of quota. Prex operators and external service maintainers may delegate this function to third parties, potentially using mechanisms such as PID controllers.

Pricing algorithms can be complex and are outside the scope of Prex itself. However, a simple option is to forgo a pricing strategy and simply follow the market.

## Quota Marketplace

The topic of pricing also suggests the potential for quantitative trading. Arbitrage opportunities can arise when multiple Prex instances offer different prices for the same provider. Furthermore, complex financial derivatives can be created.

There are convenient usage patterns that can facilitate cross-Prex trading. For instance, users do not necessarily need to deposit supported currency on every Prex instance. Because users can trade the access tokens of each Prex within them. To illustrate, consider two Prex instances, A and B. The operator of A can create an account on B, selling A's currency. Traders can deposit supported currency solely on B, purchase access tokens for this "service", and then claim A's currency on A. This is useful when the user trusts B more and wants to deposit more money on B, and only obtain A's currency when needed. Another advantage is that centralized exchanges typically have much lower transaction fees than a blockchain.

An automated trading system can establish accounts on various Prex instances, accumulate and resell quotas programmatically. It is even possible to engage in high-frequency trading, as Prex does not restrict the frequency of operations involving sold quota. As a consequence, it becomes possible to trade Prex currencies solely for profit, as described in the previous use case, without needing to purchase access tokens for any specific service.

> [!CAUTION]
> Security considerations for high-volume trading on Prex instances
> 
> When engaging in high-volume trading, it is imperative to consider the security of the accounts involved. This may involve implementing multi-factor authentication. Furthermore, it is essential to trust the Prex instance and evaluate the risk of defaults, which small users treat as disposable, as discussed in the [accounts and deposit](./account-and-deposit.md) section. Consult the [Byzantine faults](./byzantine-faults.md) section for more details.
