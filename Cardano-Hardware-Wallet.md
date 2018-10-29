# Motivation

The goal of Cardano Hardware Wallet (CHW) project is to provide an ability to work with Cardano external wallets. The main difference between regular Cardano wallet
and external one is a key: we store the _root secret key_ for regular wallet and _extended public key_ for external one. It is assumed that the root secret key of
external wallet is unavailable for us (for example, it can be stored in a secure memory of a hardware wallet), which means that all transactions made with external
wallet must be signed _externally_ before submitting to the blockchain.

Technically, external wallet can be a hardware wallet (like [Ledger Nano S](https://www.ledger.com/products/ledger-nano-s) device) or a mobile application. Cardano
is supporting it in a "wallet-agnostic way": we don't know anything about what real external wallets are, we just provide an API for them.

# WIP

Currently all CHW-related endpoints of API v1 are placed in a `WIP`-subAPI (`W`ork-`I`n-`P`rogress), so they are not a part of [official API v1 documentation](https://cardanodocs.com/technical/wallet/api/v1/) yet. These endpoints [can be found](https://github.com/input-output-hk/cardano-sl/blob/93414e0a20e25de8f6a35903cbb076a68e84334f/wallet-new/src/Cardano/Wallet/API.hs#L63) under `/api/unimplemented/` prefix, not under `/api/v1/`.

# Current State

Currently CHW-related endpoints can be roughly divided into 2 groups:

1. work with externally-signed transactions,
2. work with external wallets themselves.

## Externally-signed Transactions

The first group is presented by [2 endpoints](https://github.com/input-output-hk/cardano-sl/blob/develop/wallet-new/src/Cardano/Wallet/API/WIP.hs#L26-L33):

1. create unsigned transaction,
2. submit signed transaction.