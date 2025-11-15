## User Agent

This document describes a TypeScript implementation of a Paid User Agent [Pua](https://github.com/atticplaygroup/pua) for [Pkv](https://github.com/atticplaygroup/pkv) storage. The current implementation is designed specifically for IPFS clients to retrieve and publish content. Future iterations aim to decouple business logic and split responsibilities into multiple components for greater generality.

### Overview

A user agent typically serves two primary roles:

- **Wallet functionality:**
  - Manages instance routing by maintaining (or querying an aggregator for) instance qualities, reputations, and prices.
  - Automates spending by purchasing tokens from Prex instances, creating sessions, and returning access tokens.

- **Recommender functionality:**
  - Maximizes user experience by determining which virtual services to call, such as downloading media or invoking AI services.
  - Adheres to budget constraints by controlling monthly spending within defined limits.

### Current implementation

The current Pkv agent has the following characteristics:
- It maintains funds to interact with Prex and service provider instances.
- It includes a block broker for [Helia](https://github.com/ipfs/helia) to integrate with the IPFS stack for file retrieval.
- Budget spending controls are not yet implemented.

## Demo

(TODO)

## Usage

## Exchanger initialization

As [discussed](../overview/getting-started.md#deposit-and-account-registration), the Pua stores the mnemonic string in plaintext in memory within the browser. Never use this as a primary wallet for storing significant funds. Applications should generate a dedicated mnemonic during initialization to prevent users from mistakenly using their main wallet's mnemonic.

```typescript
const buyerMnemonics =
  'wild shiver source slam trouble talent fantasy depart sleep burger fit trumpet';
const suiNetwork = PaymentEnvironment.DEVNET;
const exchangeClient = new ExchangeClient(suiNetwork, buyerMnemonics);
```

Before proceeding, fund the wallet by transferring SUI tokens on mainnet or by calling a faucet on devnet or testnet.

### Pinning content on Pkv

For guidance on uploading content to a Pkv storage instance, refer to the implementation in [`pkv-exchanger.spec.ts`](https://github.com/atticplaygroup/pua/blob/main/test/pkv-exchanger.spec.ts).

The mnemonic is required because storage costs must be paid. If your content becomes highly popular, the Pkv storage operator may host it at no cost to earn serving fees from other viewers. The current design supports this scenario by allowing the operator to act as both buyer and seller, purchasing tokens from a Prex instance and paying themselves to host the content.

```typescript
  it('should put content', async () => {
    const dataBuf = await readFile(`${__dirname}/../../video/assets/bbb_00000.mp4`);
    const data = new Uint8Array(dataBuf);
    const sellerMnemonics = 'clog claw carpet funny popular power output reopen park wing actress time';
    const sellerClient = new ExchangeClient(exchangeClient.suiNetwork, sellerMnemonics);
    const sellerAccount = await sellerClient.registerExchangeAccount(host, 10_000_000_000);
    expect(sellerAccount.accountId).toBeGreaterThan(0);
    const [sellerDid, _] = await sellerClient.deriveUsernameAndPassword();
    const helia = await createHeliaHTTP();
    const ufs = unixfs(helia);
    const cid = await ufs.addBytes(data);
    const resourceNames = await exchangeClient.putMerkleDag(host, sellerDid, helia, cid, BigInt(86400));
    console.log(`resourceNames: ${JSON.stringify(resourceNames)}`);
    expect(resourceNames.length).to.be.greaterThan(0);
    for (const resourceName of resourceNames) {
      const [prefix, cidString] = resourceName.split('/')
      expect(prefix).toEqual('values');
      expect(CID.parse(cidString).version).toEqual(1);
    }
    merkleDagCids = resourceNames.map(
      (x) => x.split('/')[1]
    );
  });
```

## Retrieve contents

To retrieve content, you need access to a seed index instance that identifies peers providing a specific CID. Pkv communicates with this instance through the IPFS [delegated routing interface](https://specs.ipfs.tech/routing/http-routing-v1/) for routing purposes. This theoretically allows for using any IPFS delegated routing service rather than a Pkv-specific index instance.

```typescript
import { delegatedHTTPRouting } from '@helia/routers';
import { pkvBlockBroker } from '@atticplaygroup/pua/lib/pkv-broker.js';
import { PaymentEnvironment } from '@atticplaygroup/pua/proto/gen/es/exchange/v1/exchange_pb.js';
import { createHeliaHTTP } from '@helia/http';

const INDEX_URL='http://localhost:3000';

const helia = await createHeliaHTTP({
  routers: [
    delegatedHTTPRouting(PKV_URL),
  ],
  blockBrokers: [
    pkvBlockBroker({
      paymentEnvironment: PaymentEnvironment.DEVNET,
      mnemonics:
      'wild shiver source slam trouble talent fantasy depart sleep burger fit trumpet',
    }),
  ],
});
const vFetch = await createVerifiedFetch(helia);
const cid = 'bafyfoo...';
const response = await vFetch(`ipfs://${cid}`);
```

For implementation details on retrieving content, please refer to [`pkv-broker.spec.ts`](https://github.com/atticplaygroup/pua/blob/main/test/pkv-broker.spec.ts).
