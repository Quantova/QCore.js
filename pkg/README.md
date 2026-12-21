# QCore.js

[![ci](https://github.com/Quantova/QCore.js/actions/workflows/ci.yml/badge.svg)](https://github.com/Quantova/QCore.js/actions/workflows/ci.yml)
[![npm version](https://img.shields.io/npm/v/@quantovainc/qcore)](https://www.npmjs.com/package/@quantovainc/qcore)

The post quantum client core for Quantova. It signs with ML-DSA-65, builds Q1 addresses, and runs the same compiled core in the browser and in Node.

**This npm account and this package belong to Quantova Inc. It is the official Quantova client SDK. Any similarly named package published under a different account is not this one and is not from Quantova.**

## Install

```
npm install @quantovainc/qcore
```

## Quickstart

```js
const { Client, Network, core, generateSeed } = require('@quantovainc/qcore');

const GATEWAY = 'https://practice-rpc.quantova.org';

async function main() {
  // Create an account. The seed is the only backup and it never leaves the device.
  const seed = generateSeed();
  const phrase = core.mnemonicFromSeed(seed);

  // Derive the Q1 address for account index zero, and a recipient at index one.
  const from = core.address(seed, 0n);
  const to = core.address(seed, 1n);
  console.log('from', from);

  // Open a client against a node you trust. The address above is the public practice
  // gateway. A remote gateway must be https, plaintext http is allowed only to a loopback node.
  const client = new Client(GATEWAY, { network: Network.testnet() });

  // A fixed ceiling your app is willing to pay in fees, chosen here and never read back from the gateway.
  const MAX_FEE_QUON = '2000';

  // A new account holds nothing, so take faucet funds before anything else.
  // The faucet sends 10, 50 or 100 TQTOV to one address at a time.
  await fetch(GATEWAY + '/faucet/api/claim', {
    method: 'POST',
    headers: { 'content-type': 'application/json' },
    body: JSON.stringify({ address: from, amount: 10 }),
  });

  // The faucet pays you with a transaction, so wait for the balance to arrive before spending it.
  for (let i = 0; i < 40; i += 1) {
    const funded = await client.account(from).catch(() => null);
    if (funded && BigInt(funded.balance || 0) > 0n) break;
    await new Promise((wake) => setTimeout(wake, 1500));
  }

  // An account publishes its key once before it is allowed to send. This happens a single
  // time for each account and it pays a fee like any other transaction.
  await client.register(seed, 0, MAX_FEE_QUON);

  // Registration is itself a transaction, so wait for the key to be on chain.
  for (let i = 0; i < 30; i += 1) {
    const ready = await client.account(from).catch(() => null);
    if (ready && ready.has_key) break;
    await new Promise((wake) => setTimeout(wake, 1500));
  }

  // Amounts and the ceiling are decimal strings or BigInt values, never JavaScript numbers.
  const { signed, outcome } = await client.transfer(seed, 0, to, '1000', MAX_FEE_QUON);
  console.log('submitted', signed.tx_id, outcome.verdict);
}

main().catch((err) => { console.error(err.message); process.exit(1); });
```

A runnable copy of this lives in [examples/quickstart.js](examples/quickstart.js).

## Security posture

Every signature is ML-DSA-65 as standardised in FIPS 204, and addresses and transaction digests are built with SHA-3. There is no elliptic curve anywhere in this package, no secp256k1 and no ECDSA. When you send through the Client you pass a maximum fee that you choose yourself, and the Client refuses to sign when the gateway reports a fee above it, so a hostile gateway cannot inflate the fee and drain the balance. The Client also refuses an unsafe transport. A remote gateway must be reached over https, and plaintext http is allowed only to a loopback node, because a fee and a nonce read back over plaintext could be rewritten on the wire. The Quantova stack has been independently audited by [NioLabs](https://niolabs.io), and this package together with the Quantova cryptography and chain are covered by a live public bug bounty with [HackenProof](https://hackenproof.com/programs/quantova) where independent security researchers continue to test the code for rewards. The Quantova network is live on mainnet and this package targets the live network, and the faucet flow above runs on the public practice network where developers rehearse against the faucet asset TQTOV before they move to mainnet.

## What this library is for

Any browser app, extension, or Node service that holds a Quantova account, reads the chain, and sends signed transactions. A wallet, a dApp, a block explorer front end, or a faucet page. Your code does the network fetch it prefers and QCore.js derives the key, signs the transaction, and builds the request body, so nothing about the cryptography or the byte layout of a transaction is written in JavaScript. A second implementation of the signing would be a second chance to be wrong with a user's money, so there is only ever the one.

## The post quantum cryptography it handles

Quantova is post quantum from the ground. There is no elliptic curve anywhere in it, no secp256k1, no ECDSA, no Ethereum address, and no Substrate envelope. Every primitive below is Quantova's own from scratch implementation in the Q Crypto library, carrying no third party cryptography dependency, compiled into the core module that ships with this package.

1. Key derivation. Your app holds one master seed of thirty two bytes. QCore.js grows a per account seed from it with SHAKE256 over the master seed, the scheme byte, and the account index, then derives a module lattice key pair from that seed. The node runs the identical derivation, so the account a key signs from is the account that holds the funds.

2. The signing scheme. The default is the module lattice signature ML-DSA-65 as standardised in FIPS 204, carried on the wire as scheme one. The hash based signature SLH-DSA as standardised in FIPS 205 is scheme two. Signing is deterministic, so one transaction body always signs to one exact run of bytes, which makes a signed transaction reproducible and testable in a browser.

3. The address. A Quantova address is the Bech32m Q1 string that renders the SHA3 256 hash of the scheme byte together with the whole module lattice public key of one thousand nine hundred fifty two bytes. The entire public key is bound into the address. Nothing is truncated to a twenty byte hash and there is no key recovery from a signature, so one address names exactly one post quantum key.

4. The transaction. A transaction body carries the sender, the nonce, the meter limit, the fee, and the call. The bytes a signature stands over are the SHA3 256 hash of the canonical body, and a fixed Quantova transaction domain tag is bound in as the post quantum signing context, so a transaction signature can never be replayed as another kind of signed message. QCore.js assembles the body, signs the digest inside the compiled core, and returns the wrapper bytes and the transaction id ready for the gateway.

5. The payable call. `core.signPayableCall` carries a native value and an explicit chain id alongside the sender, the nonce, the meter limit, the fee, and the call, so a call to a contract can move value in the same signed body a transfer does, and the same signature can be pinned to one network. The sender and the target never enter that signature as the rendered Q1 string, since a display convention can change over time. Each is parsed back to its raw thirty two byte payload first, and that payload, never the string, is what the preimage carries, so the signature stays bound to the account and never to how an address happened to be printed.

## How it is customised to Quantova and inherits nothing from the industry

Quantova shares no wire, no address, and no unit with any other chain, and QCore.js speaks only Quantova. The address is a Q1 Bech32m string over a full post quantum key, never a hex twenty byte address and never an SS58 string. Money is counted in Quon, the smallest unit, at one million Quon to one QTOV, and it always crosses the wire as a decimal string. You pass an amount as a decimal string or a BigInt and never as a JavaScript number, because a number silently rounds above 2^53 and would sign a wrong amount. The wire is the Quantova gateway, an HTTP POST to a named method under a version prefix with a flat JSON body, not Ethereum JSON RPC and not a Substrate WebSocket. The transaction encoding is Quantova's own canonical codec, not RLP and not SCALE. The signatures come from Q Crypto, Quantova's own implementation of the lattice and hash standards written from scratch, not a borrowed library. There is no ethers, no web3, and no polkadot here.

## Creating a wallet

```js
const { generateSeed, core } = require('@quantovainc/qcore');

const seed = generateSeed();                 // thirty two random bytes in a Uint8Array from the platform source
const phrase = core.mnemonicFromSeed(seed);  // the only backup as UTF-8 bytes in a Uint8Array you can wipe
```

`core.seedFromMnemonic(phrase)` restores the seed from the twenty five words as a Uint8Array. It ignores
case and extra spacing and folds full width and other compatibility letters through a fixed table before it
looks a word up, so a phrase pasted with capitals,
non breaking spaces, or full width letters restores the same seed. A standard BIP-39 phrase from another
wallet is refused with its own error, since a Quantova phrase carries a SHA3 checksum and cannot be restored
from it.

Every seed is a Uint8Array. Call `seed.fill(0)` when you are done with it, and never print or log any part of
it. The WASM core wipes its own copies of a seed before it frees them. The phrase comes back as a Uint8Array
of UTF-8 text for the same reason, so call `phrase.fill(0)` once it has been shown, and pass it back to
`core.seedFromMnemonic` as the same bytes. No call returns the phrase as a string, because a JavaScript string can
never be wiped.

## Using it

The Client checks every number the gateway reports before it signs. A fee or balance must be a string of
the ASCII digits zero to nine, a nonce or head height must be a JSON integer, and the head is either verified
against a trusted validator roster or bounded by the genesis time and block rate of the network. The live network
carries both in the compiled core, and on a private chain you pass `genesisSecs` and `blocksPerSec` in the Network, and
a client with neither a roster nor a chain clock refuses to sign. A public network always needs a verified head.
Every Client in a process shares one signing session per chain and account, so two clients never sign two
transactions at one nonce, and a nonce the gateway reports below the one already reached is refused unless you
name it as the expected nonce. A nonce it signed once is not
signed again until you pass that nonce as the expected nonce, which is how you say the first transaction never
landed, and a gateway that rejects a transaction and then reports a later nonce is refused for the same reason.
An order nonce the gateway raises above the one the session tracked needs the expected order nonce as well.
Pass `addressBook`, a list of Q1 addresses you trust, in the Client options, and the Client refuses to sign for
a target that shares two or more leading and trailing characters with a known address, eight in all, but is a
different address. The sending accounts and every target signed for in the session are known as well.

Use core.verifyFinalityInEpoch, which binds a certificate to the epoch of the roster you pass. core.verifyFinality is deprecated and warns once, since it does not bind the epoch, and core.verifyFinalityAnyEpoch is the same check for a caller that picks the roster of the epoch itself. Each of them measures signed stake against the active set of the roster you pass and verifies only when the signers hold strictly more than two thirds of it; a roster that gives two validators one attestation key is refused. The Client chooses the roster for a block from its verified height and the network `epochLength`, never from the epoch the gateway names, and core.verifyFinalityInEpoch applies the same check. Each roster entry names the validator id, its stake, its attestation key and its sortition root with the number of slots the root covers, exactly as get_validator_set serves them, and every signer must prove its committee membership against its root. A custom `fetch` must keep TLS certificate checks on and is cut off at the same timeout as the platform fetch.

A new session does not take an order nonce above zero from the gateway alone. Name the expected order nonce, or keep `client.saveSession()` and pass it to `client.restoreSession(state)` after a restart so tracked nonces and held signatures survive. The client refuses to sign for a retired chain name such as Q-test-net-1.

Call `client.confirmInclusion(txId, genesisHash, roster, epoch)` to prove a transaction is inside a finalized block without trusting the gateway. It checks the finality certificate of the block against the genesis hash and the validator roster of that epoch you pass and trust, then checks the transaction and its position against that block. The chain includes and charges a contract call even when it reverts, so `client.confirmTransaction` confirms only a transfer or a key registration and refuses a contract call; confirm a call with `client.confirmCallEvent(txId, contract, selectorHex)`, which proves the event the contract emits in that block. `client.transaction(txId)` reports a status checked against a trusted roster with `verified: true`, reports an unchecked one as `unverified`, and refuses an unchecked status on mainnet.

A client signs for a public network only with a pinned genesis hash, taken from `network.genesisHash` or the `genesisHash` client option, and refuses when the gateway reports a different genesis or none is pinned.

One account key signs both transactions and contract orders. The two never collide, because a transaction signs under the transaction domain and an order signs a message that starts with its own tag under the machine verify context, and the contract checks the chain id, its own address and the entry selector named in the order.

Call `client.trustRoster(genesisHash, roster)` to give the client a genesis hash and a validator roster you trust. Every attestation signs the genesis hash, so a certificate from another network that reuses the chain name and keys never verifies. From then on the client checks the head the gateway reports against the finality certificate of that block before it signs, so a gateway cannot move a deadline by lying about the head. A mainnet client refuses to sign until it has a trusted roster.

Pass `fetch`, a function with the fetch signature, in the Client options to route every gateway request
through your own transport, for example one that enforces an address allow list. Without it the Client
uses the platform fetch, which on Node follows HTTPS_PROXY only when NODE_USE_ENV_PROXY is set. The
Client refuses to start when NODE_TLS_REJECT_UNAUTHORIZED is 0. Signing calls for one account run one at a
time across every Client in the process, and each Client keeps its own record of signed nonces, so keep
one Client per account to have every nonce tracked in one place.

The last argument to a Client signing call, transfer, register, call, or callSignedOrder, is a fee
ceiling, the most you are ever willing to pay in fees for one transaction. You choose it yourself, as a
fixed number your app decides on its own, before you sign. The Client reads the gateway's reported fee,
compares it to your ceiling, and refuses to sign when the reported fee is above the ceiling, so an
independently chosen ceiling is the one limit standing between a hostile gateway and your balance. It
protects you only when you pick the number yourself. If you read the gateway's own reported fee and hand
that back as the ceiling, you have set the ceiling to whatever the gateway asked for and you have no
protection at all. Pass the ceiling as a decimal string or a BigInt, never a JavaScript number, for the
same reason as the amount, because a number silently rounds above 2^53 and could set the ceiling higher
than you intended.

This comparison lives in the Client and only in the Client. The raw core.* signing functions, such as
core.sign_transfer, take the actual fee that goes on the wire, not a ceiling, and do no gateway
comparison at all. A developer who calls core.* directly has no fee cap, so reach for the Client whenever
a gateway you do not control reports the fee. The raw signing functions take the chain head and then
the genesis hash as their last two arguments. They refuse a validity deadline that is not past the head or lies more than 3600
blocks beyond it, and every signature covers the genesis hash, so a transaction signed for one network never verifies on
another network that reuses its name. A SigningSession reserves each nonce it hands out until it is signed, and a flow that stops early
frees its nonce with release.

A contract call pays one transfer fee for every started 1210 units of its meter limit, and the chain
refuses a call that pays less. The raw call signers, core.sign_call, core.signPayableCall, and
core.signAssetCall, take the transfer fee the gateway reports as their last argument and refuse to sign a
fee below `vmCallFee(transferFee, meterLimit)`, a meter limit outside 1210 to 12500000, or call arguments
above 128 KiB. Every raw signer also refuses a validity deadline of zero, which would never expire, and
core.sign_transfer refuses a transfer to the sending account itself. Numbers passed to core.* are decimal
digit strings, non negative BigInt values, or non negative safe integers, and anything else is refused
before the seed reaches the compiled core.

A Client opened for a plain url with no network signs only for a private chain. It refuses the public
practice network and any `Q-main-net-` chain until you name the network, with `Network.testnet()`, a mainnet
network and `acknowledgeMainnet: true`, or `expectedChainId`. An expected nonce you pass must be the
nonce the gateway reports, because the chain admits only the next nonce of an account.

```js
const { Client, generateSeed } = require('@quantovainc/qcore');

const client = new Client('http://127.0.0.1:8645');
const seed = generateSeed();
const to = client.address(seed, 1);

// A fixed ceiling your app is willing to pay, chosen here and never read back from the gateway.
const MAX_FEE_QUON = '2000';

// The amount is a decimal string or a BigInt, never a JavaScript number.
const { signed, outcome } = await client.transfer(seed, 0, to, '1000', MAX_FEE_QUON);
const status = await client.transaction(signed.tx_id);
```

The Client insists on a safe transport. A remote gateway must be reached over https, and plaintext
http is allowed only to a loopback node such as `127.0.0.1`, `localhost`, or `[::1]`. A base that points
plaintext http at any other host is refused when the Client is built, because a fee and a nonce read
back over plaintext are unauthenticated and rewritable on the wire and could be turned to drain funds.

An account funded by a transfer, such as a faucet claim, arrives with a balance but no key on the
chain, so it registers its key once before its first send. After that it sends as above.

```js
// Once, after the account is funded and before its first send.
await client.register(seed, 0, MAX_FEE_QUON);
```

A call that also moves value, such as a payable contract call, reaches for `core.signPayableCall`
directly. It takes the value and the chain id as explicit arguments, the value as a decimal string or a
BigInt for the same reason as an amount, and the chain id from `core.localChainId()`,
`core.mainnetChainId()`, or `core.testnetChainId()` so the network is never a magic number. It also
takes the validity deadline, the height after which the chain drops the transaction, from a head you have
verified, and the transfer fee the gateway reports so the call fee can be checked against the meter limit.
`validUntil` trusts the head the gateway reports and is deprecated; sign through the Client when you can.

```js
const { core, vmCallFee } = require('@quantovainc/qcore');

const info = await client.nodeInfo();
const transferFee = info.fee.transfer_quon;
const fee = vmCallFee(transferFee, meterLimit);
const signed = JSON.parse(
  core.signPayableCall(seed, 0n, contract, argsHex, nonce, meterLimit, fee, '1000', core.testnetChainId(), verifiedHead + 300n, transferFee, verifiedHead, genesisHash),
);
```

## The compiled core

The compiled core in this package is only the shipping form of the one Rust core, built so the same key derivation, signing, and wire code runs in a browser and in Node. It is not a virtual machine and it is not what the chain runs. The Quantova chain executes only the QVM, the container machine that runs contracts. The compiled core here is a client side build artifact and nothing more.

## TypeScript

The package ships TypeScript types in `index.d.ts`, so the Client, the core functions, and the Network helpers are all typed with no extra install.

## Builds

The package ships one guarded surface, the Client with the fee cap and the amount guard, over two
builds of the one core, and every default entry hands you that same Client. Node resolves to
the node entry, which loads the nodejs build from `pkg-node`, reads it from disk, needs no
experimental flag, works on every supported Node for both require and import, and is the build the tests
run against. A browser, or a bundler such as webpack or Vite, resolves through the exports map to the
browser entry, which wraps the bundler build in `pkg` in the identical Client, so a browser wallet gets
the fee cap and the amount guard and never the bare signing functions.

The raw builds are still reachable on their own subpaths, `@quantovainc/qcore/pkg` for the bundler build
and `@quantovainc/qcore/pkg-node` for the nodejs build. Those export only the core.* functions, with no
Client, no fee cap, and no amount guard, and are for an advanced caller who assembles the fee comparison
alone. A whole number argument above the u64 range wraps modulo 2^64 in a raw build, so such a caller
must range check every amount, fee, nonce, and expiry before the call. The default browser, import,
node, and require resolutions never reach them.

To build both from source, run `npm run build`, which produces the bundler build in `pkg` and the node
build in `pkg-node`.

The offline test scripts run with `npm test`, and they need no network and no running gateway.

## Conformance vectors

The frozen conformance vectors live in the [conformance](conformance) folder of this repository. The address derivation is in `conformance/address.derivation.json`, the transfer in `conformance/transaction.transfer.json`, and the payable call in `conformance/transaction.payable.json`. The frozen transactions were signed with a validity deadline of zero, which the binding now refuses, so each transaction vector also carries a `bounded` companion signed at a real deadline. The offline test `test-conformance.js` signs from these vectors, checks the binding matches the bounded transaction byte for byte, and checks its body is the frozen body with only the deadline moved, so a change that would move a signed transaction fails the test.

## Examples

The [examples](examples) folder holds a runnable quickstart that mirrors the one above. For fuller starters, see the Q-Scaffold and the Q-Forge repositories under the Quantova org, at https://github.com/Quantova/Q-Scaffold and https://github.com/Quantova/Q-Forge.

## Releases and provenance

Releases are published from CI by the publish workflow in `.github/workflows/publish.yml`, which runs on a pushed git tag. It runs the offline tests and publishes with npm provenance, so the published tarball carries a provenance badge that ties it to this exact public commit. The compiled client core is built from the Rust source and committed to the repository, so confirming that the shipped build matches the source means rebuilding it from this commit and comparing the bytes. Nothing is published to a registry without an explicit tag. This package handles a user's keys and a published version cannot be taken back.

For the provenance publish to run, the maintainer configures npm trusted publishing for the package, so the workflow authenticates over OIDC with no stored token.

## Security

To report a vulnerability, please disclose it privately to the Quantova team rather than through a public issue.

## Ownership and license

QCore.js is built and owned by Quantova Inc, and the signing lives in one compiled core and is never rewritten in JavaScript. It carries none of the industry stack and inherits nothing from it. It is dual licensed under the Apache 2.0 and MIT licenses so any wallet, explorer, or service may build on it, and the copyright stays with Quantova Inc.
