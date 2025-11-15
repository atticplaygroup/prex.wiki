## Getting started

This document demonstrates how to use an example service (a storage server) to illustrate Prex functionality. The walkthrough simulates these roles:

- **Prex platform administrator**: Sets up a Prex instance.
- **Index operator**: Configures a Pkv storage as an index for service discovery and additional features.
- **Service provider**: Registers an account to receive payments on the Prex instance.
- **Buyer user (agent)**: Locates the service, obtains a session, and uses the service.

> [!NOTE]
> Prex operates transparently for end users.
> 
> This guide helps you understand Prex capabilities and interaction methods. In practice, end users will employ a [user agent](./user-agent) instead of development tools like cURL. All operations remain transparent to users except for setting an initial payment budget.

This guide uses a file retrieval service as an example. The sequence diagram is:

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


## Prex operators

### Deploy a Prex instance

Install the `prex` binary via the following command:
```bash
go install github.com/atticplaygroup/prex@latest
```

Then start the gRPC service:
```bash
cp .env.example .env
prex server start
```

Prex provides [Connect-RPC](https://connectrpc.com) as its API interface. You can verify that your Prex instance is running by using the `curl` command to query the `/exchange.v1.ExchangeService/Ping` endpoint.
```bash
PREX_URL=http://127.0.0.1:50052
curl \
  --header "Content-Type: application/json" \
  -XPOST \
  -d '{"dummy":1}' \
  ${PREX_URL}/exchange.v1.ExchangeService/Ping | jq
```
A successful response will return a JSON object.
```json
{
  "pong": "pong"
}
```

## Index operators

The index is where you search for instance providers. A service is defined by its behavior. Any key-value store can serve as an index as long as it implements the protocol. For this guide, we use a PAID service implementation called `pkv` to show you what a PAID service is about.

```bash
git clone https://github.com/atticplaygroup/pkv.git
cd pkv
cp .env.example .env
DISABLE_AUTH=true go run cmd/pkv/pkv.go
```

This implementation spins up a key-value store that speaks Connect-RPC for both index and storage services. It accepts and serves `ProviderAdvertise` messages to communicate service and provider information.

```protobuf
message ProviderAdvertise {
  Instance provider_instance = 1;
  VirtualService virtual_service = 2;
  repeated string cids = 3;
  int64 price = 4;
  CoinType coin_type = 5;
  CoinEnvironment coin_environment = 6;
  repeated Instance exchanges = 7;
  google.protobuf.Timestamp expire_time = 8;
  google.protobuf.Timestamp update_time = 9;
  string signature = 10;
  // virtual service dependent extra information
  string pricing_details = 11;
}
```
Service providers use indexes to inform users about:
1. The types of services they offer
2. The locations of their service instances

### Virtual services

A `VirtualService` contains all the information needed to identify a virtual service. Any provider claiming to offer the same `VirtualService` should behave identically. Its definition isn't necessarily included in the protobuf message, as the details and implementation are described outside the message to save communication cost. For an example advertisement, see [here](../user-guides/common-services.md#storage-virtual-services).

```protobuf
message VirtualService {
  GlobalLink behavior_link = 1;
  GlobalLink variant_link = 2;
}
message GlobalLink {
  string name = 1;
  string maintainer = 2;
  string version = 3;
  string display_name = 4;
  string description = 5;
  string signature = 6;
}
```

The `maintainer` of the `behavior_link` is represented by a DID string. It serves as the authority defining the behavior of this virtual service. For example, one can define a `serve_all` behavior to deliver all files in a collection when requested. The collection contents can be specified through the `variant_link` property of the virtual service, such as by using a merkle tree root of the CIDs it serves.

Note that the `maintainer` of the `behavior_link` and the `variant_link` can be different entities. This allows multiple parties to share the same behavior while offering various service implementations.

### Instance

An instance is a running physical implementation of a virtual service. Anyone can claim to host an instance of a virtual service. However, users typically select providers with good reputations and quality service metrics—such as response latency and competitive pricing.

Both `did` and `peer_id` identify the provider of an instance and are used to check its reputation. The `multiaddrs` field contains a list of [multi-addresses](https://multiformats.io/multiaddr/) that inform users where to connect. All listed endpoints should provide identical behavior.

## Service provider

As a service provider for a storage server, you need toset up a Prex account for buyers to purchase tokens, which are session creation tokens that buyers forward to your instance. Each session contains balance information. When all balances are exhausted or the session's TTL expires, the session will be garbage collected.

### Start a paid storage server

Clone the Pkv repo and copy `.env.example` as shown in the [index setup section](#index-operators), then run:

```bash
GRPC_PORT=50053 go run cmd/pkv/pkv.go
```

For this demonstration, the instance uses memory-based Redis for storage. In production environments, you'll typically want to store data on disks using a Redis-compatible solution like [Kvrocks](https://github.com/apache/kvrocks). For our demonstration, the memory-based approach works fine.

### Service discovery

Register your storage server instance at an [index](#index-operators). We disabled authorization requirements when deploying our index for simplicity. In production, every registration would require payment for a session to protect the index from abuse by ensuring users pay for the space and time their instance occupies.

```bash
SELLER_DID=did:example:seller
INDEX_URL=http://localhost:50051
curl -XPOST -H "Content-Type: application/json" \
  -d '{
    "advertisement": {
      "providerInstance": {
        "did": "'"${SELLER_DID}"'",
        "peer_id": "12D3KooWKiX28sD5zRiHgdwuNAgikjrHzKE7KaeWeN55DAUKMJnz",
        "multiaddrs": [
          "/ip4/127.0.0.1/tcp/3010/http"
        ]
      },
      "virtualService": {
        "behaviorLink": {
          "name": "serve_all",
          "maintainer": "did:example:foo",
          "version": "v0.1.0"
        },
        "variantLink": {
          "name": "doesnt_matter",
          "maintainer": "did:example:proposer",
          "version": "v0.1.0"
        }
      },
      "cids": [],
      "price": 100,
      "coinType": 1,
      "coinEnvironment": 4,
      "exchanges": [
        {
          "did": "did:key:z6MktULudTtAsAhRegYPiZ6631RV3viv12qd4GQF8z1xB22S",
          "ID": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
          "multiaddrs": [
            "/ip4/127.0.0.1/tcp/50052/http"
          ]
        }
      ],
      "expireTime": "'$(date -d tomorrow +%Y-%m-%dT%H:%M:%S.0000Z)'",
      "updateTime": "'$(date +%Y-%m-%dT%H:%M:%S.0000Z)'",
      "signature": "todo"
    }
  }' "${INDEX_URL}/kvstore.v1.KvStoreService/RegisterInstance"
```

You can verify your instance registration by [searching for it](#search-for-virtual-service).

### Deposit and Account Registration

Both service providers and end users need to pay for PAID services, including Prex. The first step is setting up an account. Service providers must also pay because their accounts consume Prex resources for storage and OLTP transaction overhead. This approach helps Prex resist abuse while remaining autonomous and incentivized.

> [!NOTE]
> However, wouldn't a truly permissionless system eliminate the need for accounts?
> 
> Although Prex aims to be permissionless, it operates on a PAID model. In theory, payments could be processed with each use through methods like cryptocurrency or [Stripe](https://stripe.com) (a feature in progress). However, to reduce delays and transaction costs, you can choose "batch payments" essentially creating a pseudo account. The registration process is sybil-resistant because it links to deposits, while remaining privacy-friendly without requiring personal verification like phone numbers.

Currently, account creation requires payment in Sui cryptocurrency. For details, see [the account creation guide](./account-and-deposit#account-registration). For now, you can use the [`scripts/register-account.sh`](https://github.com/atticplaygroup/prex/blob/main/scripts/register-account.sh) script can be used. This script performs the following actions:

- Generates a new Sui private key and stores it in a YAML configuration file at `${PREX_CONFIG_PATH}`.
- Requests Sui tokens from a devnet faucet.
- Obtains the deposit address from a Prex instance and transfers Sui tokens to it.
- Retrieves the deposit transaction's digest from a Sui devnet node.
- Uses the Sui private key to sign a [personal message](https://sdk.mystenlabs.com/dapp-kit/wallet-hooks/useSignPersonalMessage) of a challenge issued by the Prex instance to verify transaction ownership.
- Tells the Prex instance to check the transaction and signature, completing the new account creation.

> [!NOTE]
> Why is Sui used, and is using a blockchain mandatory?
> 
> No. Currently, Sui is utilized due to its convenience and the team's familiarity with it, as well as to showcase Prex's capabilities for open use. However, Prex is designed to support various payment options, including conventional methods like Stripe. There are plans to transition to integrated payment solutions such as [HyperSwitch](https://github.com/juspay/hyperswitch), and to incorporate additional onboarding and security methods for regulatory purposes like traditional OAuth registration.

In this example, an account is being created for a service provider, referred to as the "seller". For demonstration purposes, the seller's private key will be stored in a file located at /tmp/seller.yml.
```bash
bash scripts/register-account.sh /tmp/seller.yml
```
Response example:
```json
{
  "account": {
    "name": "/accounts/4",
    "accountId": "4",
    "username": "YbV75/qpx0SbYZV8eu8B9u3909Y7nGJfZNF8gjj+GD/fUjaAScf096SZuvFXcnUc",
    "expireTime": "2025-04-18T08:48:14.561049Z",
    "balance": "100000000"
  }
}
```

Within Prex, every account has an associated `expireTime`, reflecting the cost of maintaining its presence within the database. Once this time elapses, the account is removed. It's also important to note that the `username` is automatically derived as a DID and is intended for machine management rather than direct human interaction. It is [derived from the mnemonic phrase](https://github.com/atticplaygroup/prex/blob/main/cmd/client/client.go#L71) stored within the `seller.yml` file.

> [!NOTE]
> Is storing sensitive mnemonics in plain text a security risk?
> 
> Yes, storing a private key in plain text where it's accessible to all programs is inherently risky. However, Prex accounts are intentionally designed to be easily replaceable, prioritizing ease of use over absolute security in line with a "permissionless" design philosophy.
> 
> Prex instances are treated as semi-trusted entities. While reputable instances may be dependable for a period, they could also cease operations at any time. Engaging in transactions inherently involves a degree of financial risk. This approach aims to improve the economic efficiency of Prex itself, enabling smaller operators to enter the market more easily and build trust through conventional means.
>
> In summary, **Prex user agents should avoid storing substantial funds**. An amount sufficient for a monthly budget, like around $10, is adequate. Even in the event of theft, the financial loss would be limited.

Now you have setup the index and Prex. Wait for your users to come to your instance for service.

### Withdraw your earnings

Once tokens are sold they are considered finalized. Therefore the service provider can withdraw earnings immediately. To withdraw, you first need to login into Prex, then call the withdraw API.

To login:
```bash
bash scripts/login-account.sh /tmp/seller.yml
```
Response example:
```json
{
  "account": {
    "name": "accounts/3",
    "accountId": "3",
    "username": "cYL6U2thMmrZq1ggtdfxEp+q0oDWZ9QPB4vLT+zGqMcpPjI7pQhkb65R/v3625Bm",
    "expireTime": "2025-04-18T06:31:14.032170Z",
    "balance": "99999900"
  },
  "accessToken": "eyJhb..."
}
```

Then use the `accessToken` to withdraw:

```bash
ACCESS_TOKEN=eyJhb...
curl -XPOST -H 'Content-Type: application/json' \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -d '{
    "withdrawal": {
      "address_to": "0x1111",
      "amount": 1000000000,
      "priority_fee": 100
    },
    "withdrawAll": false
  }' ${PREX_URL}/exchange.v1.ExchangeService/CreateWithdraw
```

This will create a pending withdrawal, waiting for a batch process. If you are impatient, you can trigger a process too, paying for the cost. Or you can wait for some other impatient guy to trigger it for you.

```bash
ACCESS_TOKEN=eyJhb...
curl -XPOST -H 'Content-Type: application/json' \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -d '{
    "limit": 1000
  }' ${PREX_URL}/exchange.v1.ExchangeService/BatchProcessWithdraws
```

It will fetch at most 1000 pending withdrawals, and trigger a batch withdrawal to Sui addresses on the chain. The ranking is by `priority_fee` on withdrawal request creation. It will return a transaction digest for you to watch.
If the digest is not included on the blockchain for a long time, contact the Prex instance operator to replay the transaction with the same digest. In the future we can implement an API to replay automatically because Sui transactions are idempotent, which will make Prex to be fully autonomous.

## Buyer user

Now as a user you want to find a storage server. You know the virtual service's `behavior_link` and `variant_link`. You will first search for which instances provide it, along with their exchanges in the `ProviderAdvertise` message. Then you buy token from some Prex instances, create session, and finally using the session to get served.

### Search for virtual service

Check your registration by visiting the index for provider advertisements.

```bash
curl -XPOST -H "Content-Type: application/json" \
  -d '{
    "virtualService": {
      "behaviorLink": {
        "name": "serve_all",
        "maintainer": "did:example:foo",
        "version": "v0.1.0"
      },
      "variantLink": {
        "name": "doesnt_matter",
        "maintainer": "did:example:proposer",
        "version": "v0.1.0"
      }
    }
  }' "${INDEX_URL}/kvstore.v1.KvStoreService/SearchInstance"
```

Pick your favorite instance and pay for it on the exchanges listed. You don't need to register accounts on the instance. The instances are permissionless and only recognizes session creation tokens to create a session and monitors resource usage based on it.

### Deposit and register Prex account

The account registration process is being repeated to create a second account, named `buyer` because the seller and buyer must be distinct when purchasing tokens.

```bash
bash scripts/register-account.sh /tmp/buyer.yml
```

Then login to get account ID and the access token for this Prex session.
```bash
bash scripts/login-account.sh /tmp/buyer.yml
```

### Acquiring session creation tokens for external instances from Prex

To utilize a PAID service through Prex, the initial step is to acquire session creation tokens. Note that the `ACCESS_TOKEN` here is not the same as the session creation token. It is for intenral use of Prex. You get it after login inside Prex. The session creation token you are buying is for the external instance to access.

To buy a token:
```bash
BID_PRICE=200
SERVICE_ID=4
ACCOUNT_ID=4
ACCESS_TOKEN="eyJhb..."
curl -XPOST -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "audience": "did:example:seller",
    "amount": 10000000000
  }' "${PREX_URL}/exchange.v1.ExchangeService/BuyToken"
```

It will return a signed JWT as the session creation token. Here the audience DID is same as the username of the seller inside this Prex instance.

Next the user send the session creation token to the instance to create a session.

```bash
STORAGE_URL=http://localhost:50053
SESSION_CREATION_TOKEN="eyJhb..."
curl -XPOST -H "Content-Type: application/json" \
  -d '{
    "jwt": "'${SESSION_CREATION_TOKEN}'"
  }' ${STORAGE_URL}/kvstore.v1.KvStoreService/CreateSession
```

It will return a session token JWT to be used inside the instance.
```json
{
  "session": {
    "session_id": "foobar",
    "balance": 10000000000
  },
  "jwt": "eyJhb..."
}
```

You can replay the session creation request to query the latest balance. Different operations on the instance will cost a different and dynamic price depending on the resource usage, competitiveness of other users etc.

Use it like a standard authorizor token inside the resource instance. For example, fetch data from it:

```bash
curl -XPOST -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${SESSION_JWT}" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "values/bafyfoo..."
  }' "${PREX_URL}/kvstore.v1.KvStoreService/GetValue"
```

## Conclusion

In this guide you created your own Prex and Pkv instances. You provided services for buyers, and acted as buyers to purchase services. In this example, all services are PAID:

| Service | **P**ermissionless | **A**utonomous | **I**ncentivized | **D**ecoupled |
| --- | --- | --- | --- | --- |
| Index | Yes | Almost, if you automatically remove low scored instances when storage gets full. Then it will never out of disk space thus autonomous. | Yes if you charge registration and search requests | Yes, because instances can register on multiple indexes and users can switch among them seamlessly. |
| Prex | Yes because account registration only needs deposit from a permissionless blockchain | Yes because it will never bankrupt (run into negative total balance) | Yes because you can charge every operation and profit from priority fees of withdrawals | Yes because users can switch among all exchanges an instance provider lists |
| Storage | Yes because session creation only needs token bought permissionlessly from Prex | Yes because prices goes up when storage space is running out. So it won't break down due to storage. | Yes because value creation and fetching both earns | Yes because users can store or fetch on multiple Pkv instances |

You also learned about how a virtual service decouples what buyers need and who provides them. Its global uniqueness per (name, maintainer, version) makes it possible to identify single user needs. It is also future-proof by being updatable from a single maintainer without consensus problems.

## Further reading

- Learn how Prex manages [accounts, deposits](../user-guides/account-and-deposit.md) and [withdrawals](../user-guides/withdraw.md).
- Learn about Pkv and its virtual service as a [commonly used PAID service](../user-guides/common-services.md).
- Build a JavaScript application with Pua library as a [user agent](../user-guides/user-agent.md).
