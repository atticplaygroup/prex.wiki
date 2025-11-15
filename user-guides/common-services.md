## Common Services

Our infrastructure includes PAID versions of commonly used services like Redis for caching and S3 for storage, designed for integration with other applications. Currently, we offer only a key-value store service, with additional services planned for future release.

### Using Pkv as a storage provider

In the [getting-started guide](../overview/getting-started.md), Pkv serves both as index and storage because both can be abstracted as key-value storage. This section provides guidance on using Pkv specifically as a storage service.

### Session management

Most operations in PAID services incur costs, with [some extremely cheap operations being an exception](../overview/design-decisions.md#disallow-get-and-list-methods-or-allow-when-unauthenticated). To control usage, sessions are created by purchasing a session creation token from a Prex instance. When reused, a session creation token returns the same `session_id` and updated `balance`.

Each session maintains an associated `balance`, which is deducted on every API request. This deduction is handled by a session management interceptor that calculates costs dynamically based on request resource usage. This process is managed by the external instance outside of Prex.

To begin, obtain a `SESSION_JWT` by purchasing a session creation token from a Prex instance. Call the following API:

```bash
PKV_HOST=http://localhost:50052
SESSION_CREATION_TOKEN=eyJh...
curl -XPOST -H "Content-Type: application/json" \
  -d '{
    "jwt": "'${SESSION_CREATION_TOKEN}'"
  }' ${PKV_HOST}/kvstore.v1.KvStoreService/CreateSession
```
### Permissionless writing of values

You can write any byte value using the `CreateValue` API, which accepts two [multiformats](https://github.com/multiformats/multicodec) codecs: raw and [dag-pb](https://ipld.io/specs/codecs/dag-pb/spec/). These formats are sufficiently general to represent a filesystem structure through recursion.

To upload content in TypeScript, use Pua library's [putMerkleDag](user-agent.md#pin-contents-on-pkv) method. This method recursively encodes a file or directory using [unixfs](https://github.com/ipfs/helia-unixfs), then uploads the encoded bytes as multiple `values` to Pkv. All content on Pkv has a TTL for expiration.

You may also manually upload content by calling the `CreateValue` API with curl:

```bash
SESSION_JWT=eyJh...
curl -XPOST -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${SESSION_JWT}" \
  -d '{
  "codec": 1,
  "value": "bAsE64Enc0dedVa1u3==",
  "ttl": "3d"
}' ${PKV_HOST}/kvstore.v1.KvStoreService/CreateValue
```

(FIXME: above curl does not work because connect RPC syntax is different from grpc-gateway on bytes and duration representation. But this illustrates how you can do it manually.)

If a value already exists, calling `CreateValue` extends its TTL. For TTL extension only, use the `ProlongValue` API instead because it avoids uploading the full value.

```bash
curl -XPOST -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${SESSION_JWT}" \
  -d'{
  "max_size": 1000000000,
  "name": "values/bafyfoo...",
  "ttl": "3d"
}' ${PKV_HOST}/kvstore.v1.KvStoreService/ProlongValue
```

The `max_size` parameter is used to calculate the request price in the interceptor. During processing, if the actual value size exceeds this limit, the request is rejected without refunds.

### Permissionless reading of values

In TypeScript, you can use [`pkvBlockBroker`](https://github.com/atticplaygroup/pua/blob/main/src/lib/pkv-broker.ts) from the Pua library to create a [VerifiedFetch](https://github.com/ipfs/helia-verified-fetch) object in Helia to retrieve content following our [retrieve contents guide](user-agent.md#retrieve-contents). It supports additional instance routing to select from multiple available instances, handling the complete process of purchasing tokens and creating sessions as needed.

Alternatively, you can retrieve content manually with the following curl command:
```bash
curl -XPOST -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${SESSION_JWT}" \
  -d'{
  "name": "values/bafyfoo..."
}' ${PKV_HOST}/kvstore.v1.KvStoreService/GetValue
```

### Access-controlled reading

Some applications, such as email services, require access control where only the owner of an email should view incoming messages. This can be implemented by encrypting stored content. However, this raises the question of how to notify the receiver of new content without leaking information publicly.

Pkv addresses this by supporting stream values created with `CreateStreamValue`, which can be filtered by receiver by setting `accounts/{subject_name}`. Only users with a valid `AuthToken` from a recognized Identity Provider (IdP) can access stream values. For a complete email usage example, refer to our [documentation](https://github.com/atticplaygroup/pkv/tree/main/examples/email).

Stream values are designed to function as pointers to (encrypted) content. Therefore, their sizes should be minimized to reduce the risk of spamming readers with numerous large content streams.
## Pkv as index provider

### Storage virtual services

In a PAID service system, an index serves as a lookup for provider instances given a [virtual service](../overview/getting-started.md#virtual-services). A virtual service is identified by a `behavior_link` and a `variant_link`. For more information about virtual services in general, see [here](../overview/getting-started.md#virtual-services).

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

This section focuses specifically on Pkv's virtual service implementation, where:
- The behavior defines how an instance provider should serve a file
- The variant defines the set of files that the provider serves

Instance operators register their instances using `ProviderAdvertise` messages.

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

Below is an example of a `ProviderAdvertise` message:
(TODO: Organize more modularily for general virtual service advertisements.)

- `providerInstance`: Describes how to access and identify the instances.
  - `did`: A public identifier for the instances that shares the same reputation as the operator. When an operator runs multiple instances, they may have different `peerId` and `multiaddrs` but the same `did`.
  - `multiaddrs`: A list of [multiaddr](https://multiformats.io/multiaddr/) locations where this instance can be accessed.
  - `peerId`: The IPFS peer ID of this instance, used to identify it. This follows the same format as an [IPFS peer ID](https://docs.ipfs.tech/how-to/peering-with-content-providers/). Currently not used for routing since Pkv doesn't depend on libp2p.
- `virtualService`: Identifies the behavior of the instance and which files it serves.
  - `behaviorLink`: Defines the behavior. Example: `serve_all` as shown below.
    - `maintainer`: The authority that maintains this `behaviorLink` definition. The maintainer can update the definition by publishing a new `behaviorLink` with an increased `version` field publicly. The tuple (name, maintainer, version) must uniquely identify the behavior. If two `behaviorLink`s with the same (name, maintainer, version) but different descriptions are found, the maintainer is considered dishonest.
    - `name`: Identifies the virtual service being described by the maintainer.
      - `serve_all`: An example behavior definition. All files in the variant link must be available in the file serving instance. The `variantLink` should represent the merkle tree root of a list of [CID](https://docs.ipfs.tech/concepts/content-addressing/)s. (Alternative behaviors could be developed in the future, such as serving only files from the merkle link that pass a spam filter model based on predicted scores above a threshold. The behavior proposer could define this in detail later.)
    - `version`: A (possibly semantic) version identifier that should monotonically increase over time and never revert, similar to a git branch. Whether users should automatically update to the latest version depends on the virtual service definition, as decided by the maintainer.
    - Other fields not shown but planned for future implementation:
      - `signature`: Signs this `behaviorLink` to ensure integrity and trace repudiation. The corresponding public key should match the `maintainer`.
      - `displayName`: A user-friendly name that may vary by `name` and `version`.
      - `description`: Optional description. For conciseness, we recommend including a link with signature integrity that points to detailed documentation.
  - `variantLink`: Generally identifies a variant defined by the behavior. For Pkv's storage behaviors like `serve_all`, it specifies the set of files being served.
    - `name`: The merkle tree root of CIDs for files being served. The calculation method follows the behavior defined in the `behaviorLink`.
    - `maintainer`: Identifies who proposed the file set.
    - `version`: Same usage as in `behaviorLink`.
- `cids`: The list of CIDs being served. For the `serve_all` behavior, the merkle tree it forms must exactly match the `name` of `variantLink`.
- `price`: Reference price per KB transferred when serving a file. The balance of a [session](../overview/getting-started.md#acquiring-session-creation-tokens-for-external-instances-from-prex) will be deducted for each file fetching request.
- `coinType` and `coinEnvironment`: Specify which coin and environment the instance provider supports, for example, `Sui` and `devnet`.
- `exchanges`: List of exchanges trusted by the instance provider where buyers can purchase session creation tokens.
- `signature`: Ensures integrity and provides traceability for repudiation of this advertisement.

```json
{
  "advertisement": {
    "providerInstance": {
      "did": "did:key:z6MkjxCTub83DtMhvoZSCmwkMR6AHZ1xXRJqtMScup62fWQK",
      "peerId": "12D3KooWKiX28sD5zRiHgdwuNAgikjrHzKE7KaeWeN55DAUKMJnz",
      "multiaddrs": [
        "/ip4/127.0.0.1/tcp/50051/http"
      ]
    },
    "virtualService": {
      "behaviorLink": {
        "name": "serve_all",
        "maintainer": "did:example:foo",
        "version": "v0.1.0"
      },
      "variantLink": {
        "name": "bafkreiedmjb3molwjekmsglh4ukyvj2wqg6kfqx6vsas34syfgqgvitkee",
        "maintainer": "did:example:proposer",
        "version": "v0.1.0"
      }
    },
    "cids": [
      "bafkreiavcs6vzwpfmzbgmv7tqznntxt5o2hrnlyljnl4pdtn4rtk7ux664",
      "bafkreiepisknsjkso33wxxta5i7voiyzulfrghh2uryxyd5ptin7v5rbva",
      "bafkreiep756fqmdgp2klajv25feea4txal7uuixiskz676d62oma7gndzu",
      "bafkreibaxl6z3plfboy4ufbfdultkkn7dyvoouv4o2luhhddcmxtsjyfue",
      "bafkreicigr2y3oxhbj3ruqv47guz34arud62uhdeh7n6k7sh6ic55w6lgq",
      "bafybeievlej43fqr3jrfqmkviqdmnkdf7hv3fa22ll4ln7m6czjc22q5xe",
      "bafkreiczu3hchqxcnpt4mjvktbo6qtn4uo5zqazgzkvt26scve222oz4ke"
    ],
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
    "expireTime": "2025-10-09T06:17:43.0000Z",
    "updateTime": "2025-10-08T06:17:43.0000Z",
    "signature": "todo"
  }
}
```

You may already notice the layered design of maintainers. An advertisement is the collaboration of multiple decoupled parties:

- **Index provider**: Operates the index that handles requests by users searching for instance providers.
- **Instance provider**: Offers instances of virtual services, identified by the `did` field in `providerInstance`.
- **Behavior proposer**: Defines and maintains virtual service behaviors, identified by the `maintainer` field in a `behaviorLink`.
- **Content proposer**: Identifies worthwhile content for serving, identified by the `maintainer` field in a `variantLink`.
- **Exchange**: Operates Prex instances, identified by `did` fields in `exchanges`.

This layered approach ensures users can seamlessly switch between parties if any become dishonest.

### Register instance

Similar to an [IPNI](https://github.com/ipni/specs/blob/main/IPNI.md#ipni-interplanetary-network-indexer) index, instance providers can register with a Pkv instance to make themselves discoverable. Registration is performed by calling the `Register` API of a Pkv instance. Then who provides the register service itself? This is also addressed through the virtual service model—users can query for an initial seed index instance they trust to bootstrap their search, and find one it trusts to register on.

For usage:
- See a curl request example for registration [here](../overview/getting-started.md#service-discovery).

### Search instance

As a simple key-value store rather than a full inverted index, Pkv offers only basic search functionality. Given a virtual service identified by a `behaviorLink` and `variantLink` pair, it returns a ranked list of `ProviderAdvertise`s. Current ranking is based on registration time. To prevent abuse from repeated registrations, we may later implement auction-based ranking.

For usage:
- See a curl request example for searching [here](../overview/getting-started.md#search-for-virtual-service).
