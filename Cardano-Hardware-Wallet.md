## Motivation

The goal of Cardano Hardware Wallet (CHW) project is to provide an ability to work with Cardano external wallets. The main difference between regular Cardano wallet
and external one is a key: we store the _root secret key_ for regular wallet and _extended public key_ for external one. It is assumed that the root secret key of
external wallet is unavailable for us (for example, it can be stored in a secure memory of a hardware wallet), which means that all transactions made with external
wallet must be signed _externally_ before submitting to the blockchain.

Technically, external wallet can be a hardware wallet (like [Ledger Nano S](https://www.ledger.com/products/ledger-nano-s) device) or a mobile application. Cardano
is supporting it in a "wallet-agnostic way": we don't know anything about what real external wallets are, we just provide an API for them.

## WIP

Currently all CHW-related endpoints of API v1 are placed in a `WIP`-subAPI (`W`ork-`I`n-`P`rogress), so they are not a part of [official API v1 documentation](https://cardanodocs.com/technical/wallet/api/v1/) yet. These endpoints [can be found](https://github.com/input-output-hk/cardano-sl/blob/93414e0a20e25de8f6a35903cbb076a68e84334f/wallet-new/src/Cardano/Wallet/API.hs#L63) under `/api/unimplemented/` prefix, not under `/api/v1/`.

## Current State

Currently CHW-related endpoints can be roughly divided into 2 groups:

1. work with externally-signed transactions,
2. work with external wallets themselves.

### Externally-signed Transactions

The first group is presented by [2 endpoints](https://github.com/input-output-hk/cardano-sl/blob/develop/wallet-new/src/Cardano/Wallet/API/WIP.hs#L26-L33):

1. create unsigned transaction,
2. submit signed transaction.

The workflow is:

1. User creates new unsigned transaction using [`newUnsignedTransaction`](https://github.com/input-output-hk/cardano-sl/blob/develop/wallet-new/src/Cardano/Wallet/API/WIP/Handlers.hs#L53).
2. User signs this transaction (technically he provides signatures for every inputs of this transaction to provide proofs that he has a right to spend this money).
3. User sends this transaction with signatures to Cardano again using [`submitSignedTransaction`](https://github.com/input-output-hk/cardano-sl/blob/develop/wallet-new/src/Cardano/Wallet/API/WIP/Handlers.hs#L67), after that this transaction will be submitted to the blockchain.

These endpoints are implemented in [`develop` branch](https://github.com/input-output-hk/cardano-sl/blob/develop/wallet-new/src/Cardano/Wallet/API/WIP/Handlers.hs#L49-L74), without dependencies from the old `wallet`.

**IMPORTANT**: Please note that currently work with externally-signed transactions in `develop` is implemented for _regular_ wallets, not for _external_ ones. Particularly,
we generate _change address_ internally as usual, but it would be impossible for regular wallets (because current address derivation scheme doesn't allow us to generate a new
address without the root secret key).

### External Wallets

The second group is presented by 2 endpoints:

1. create/restore external wallet,
2. delete external wallet.

Creation of the external wallet is the same process as for regular one, but we receive not a backup phrase (12-words mnemonic),
but Base58-encoded _extended public key_ and then store it locally in the file (as we do for root secret keys).

Restoring of the external wallet is the same process as for reular one: if we know that external wallet was used previously,
we can create it and immediately synchronize it with the blockchain to retrieve its transaction history. It is possible for
external wallet to do such a synchronization, because wallet decrypt credentials can be built from the public key, we don't
need the root secret key for it.

These endpoints are implemented in `CO-427-foundation` branch, with some dependencies from the old `wallet`. PR can be found [here](https://github.com/input-output-hk/cardano-sl/pull/3749/).

## Integration Tests

Currently we have integration tests for externally-signed transactions only (i.e. for `postUnsignedTransaction` and `postSignedTransaction` endpoints). It can be found in `mafo/CO-424-minimum` branch. PR can be found [here](https://github.com/input-output-hk/cardano-sl/pull/3780/).

## TODO

1. Finish PR `#3749` and merge it in `develop`.
2. Add integration tests for endpoints for working with external wallets (create, restore, delete).