# Hardware Wallet

## Motivation

The goal of Cardano Hardware Wallet (CHW) project is to provide an ability to
work with Cardano external wallets. The main difference between regular Cardano
wallet and external one is a key: we store the _root secret key_ for regular
wallet and _extended public key_ for external one. It is assumed that the root
secret key of external wallet is unavailable for us (for example, it can be
stored in a secure memory of a hardware wallet), which means that all
transactions made with external wallet must be signed _externally_ before
submitting to the blockchain.

Technically, external wallet can be a hardware wallet (like [Ledger Nano
S](https://www.ledger.com/products/ledger-nano-s) device) or a mobile
application. Cardano is supporting it in a "wallet-agnostic way": we don't know
anything about what real external wallets are, we just provide an API for them.


## Design

### External Wallets

TODO: Align with BIP-44 derivation scheme

### Externally-Signed Transactions

An external wallet doesn't own any private keys, so signing happens "offline"
and is left to the user.

1. User creates new unsigned transaction 
1. User signs this transaction providing signatures (a.k.a witnesses) for every inputs of this transaction using the corresponding private key.
1. User sends this transaction with signatures.
