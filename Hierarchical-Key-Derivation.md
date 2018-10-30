# Address Derivation Scheme à la BIP-44 

# Team Members

| Name             | GitHub Handle    | Focus |
| ---              | ---              | ---   |
| Ante Kegalj      | @akegalj         | 25%   |
| Denis Shevchenko | @denisshevchenko | 100%  |
| Matthias Benkort | @KtorZ           | 50%   |
| Ryan Lemmers     | @ouroboros       | 100%  |

# Current State of Affairs

## Cardano Address
                                                                                                                                                                                                 
```
+----------------------------------------------------------------------------------------------------------+
|                            Base-58 Encoded CBOR-Serialized Object with CRC*                              |
|                                                                                                          |
| DdzFFzCqrhstiVdBdYEAmpLPtSWxFYyhS5qXsr8NcwUiYsNRGPCrxHxoZAU8HqXcciT7T8srYcBLq29xJD4xZw16REKyhJC9PFGgPSbX |
|                                                                                                          |
+----------------------------------------------------------------------------------------------------------+
                                                     |
                                                     |
                                                     v
+----------------------------------------------------------------------------------------------------------+
|       Address Root        |            Address Attributes              |             AddrType            |
|                           |                                            |                                 |
|  Opaque Hash (224 bits)   |  Derivation Path* + Stake + Network Magic  |  PubKey | (Script) | RedeemAddr |
|                           |             (open for extension)           |      (open for extension)       |
+----------------------------------------------------------------------------------------------------------+
             |                 |                                           
             |                 |   +-----------------------------------+   
             v                 |   |         Derivation Path           |   
+---------------------------+  |-->|                                   |   
|  SHA3-256 >> Blake2b_224  |  |   |  ChaChaPoly* AccountIx/AddressIx  |   
|                           |  |   +-----------------------------------+   
|  -AddrType                |  |                                           
|  -ASD* (~AddrType+PubKey) |  |   +-----------------------------------+   
|  -Address Attributes      |  |   |        Stake Distribution         |   
+---------------------------+  |   |                                   |   
                               |-->|   BootstrapEra | (Single | Multi) |   
                               |   +-----------------------------------+   
                               |                                           
                               |   +-----------------------------------+   
                               |   |           Network Magic           |   
                               |-->|                                   |   
                                   |  Addr Discr: MainNet vs TestNet   |   
                                   +-----------------------------------+   

```
<p align="center"><small>Fig 1.</small></p>


- (\*) CRC: [Cyclic Redundancy Check](https://computer.howstuffworks.com/encryption7.htm);
  sort of checksum, a bit (pun intended) more reliable.

- (\*) ASD: Address Spending Data; Some data that are bound to an address. It's
  an extensible object with payload which identifies one of the three elements:  
    - A Public Key (Payload is thereby a PublicKey)  
    - A Script (Payload is thereby a script and its version)  
    - A Redeem Key (Payload is thereby a RedeemPublicKey)  

- (\*) Derivation Path: Note that there's no derivation path for Redeem nor
  Scripts addresses!

- (\*) ChaChaPoly: Authenticated Encryption with Associated Data; See [RFC
  7539](https://datatracker.ietf.org/doc/rfc7539) We use it as a way to cipher
  the derivation path using a passphrase (the root public key).


## Key Derivation

Key derivation in cardano-sl happens in several places. The main idea is that
an initial key is created by some combination of HMAC ad Ed25519 cryptographic
function from a seed (encoded in the form of mnemonic words) and a passphrase.
From this wallet Key, other keys can be derived provided the passphrase is
known. 


```
+----------------------------------------------------------------------------------------------------------+
|                      BIP-39 Encoded 128 bits Seed with CRC a.k.a 12 Mnemonic Words                       |
|                                                                                                          |
|           squirrel material silly twice direct slush pistol razor become junk kingdom flee               |
|                                                    +                                                     |
|                                         Base58-Encoded Passphrase                                        |
|                                                                                                          |
+----------------------------------------------------------------------------------------------------------+
                        |                                                     
                        |                                                    
                        v                                                     
+--------------------------------------------------+   +---------------------------------------------------+
|              Wallet Private Key                  |-->|                Wallet Public Key                  |
+--------------------------------------------------+   +---------------------------------------------------+
                        |                                                     
                        | (+ passphrase)                                                   
                        v                                                     
+--------------------------------------------------+   +---------------------------------------------------+
|             Account Private Key                  |-->|                Account Public Key                 |
+--------------------------------------------------+   +---------------------------------------------------+
                        |                                                     
                        | (+ passphrase)                                                     
                        v                                                     
+--------------------------------------------------+   +---------------------------------------------------+
|             Address Private Key                  |-->|                Address Public Key                 |
+--------------------------------------------------+   +---------------------------------------------------+
```
<p align="center"><small>Fig 2.</small></p>

## Operations

### Create an Address

> - `deriveLvl2KeyPair` from `Pos.Core.Common.Address`
> - `createHDAddressH` from `Pos.Core.Common.Address`
> - `createHdRndAddress` from `Cardano.Wallet.Kernel.Addresses`

For a given account of a wallet, we create a new address via the following steps:

  - Pick random index from [2^31+1, 2^32] 
  - Create a new address from 
    - The Address' index
    - The Account's index
    - The Network Magic
    - The Wallet Private Key


### Sign a Transaction

> - `deriveLvl2KeyPair` from `Pos.Core.Common.Address`
> - `checkPubKeyAddress` from `Pos.Core.Common.Address`
> - `newTransaction` from `Cardano.Wallet.Kernel.Transaction`
> - `verifyKnownInputs` from `Pos.Chain.Txp.Toil.Utxo.Functions`

Nodes check that the witness' signature is valid. The signature is made by the
wallet, when constructing a transaction from the address' private key 


For each input in a transaction, we do the following steps:

  - Derive the Address' private key from
    - The Account's index
    - The Address' index
    - The Wallet's Private Key (Use to derive the Account's one and then, the Address' one)
    - The Spending Password
  - Derive the Public key from the Private Key
  - Create a Witness by signing the hash of the transaction using the Private Key


### Identify whether an Address is ours

> - `isOurs` from `Cardano.Wallet.Kernel.Restore`
> - `decryptHdLvl2DerivationPath` from `Cardano.Wallet.Kernel.Decrypt`
> - `decryptAddress` from `Pos.Wallet.Web.Tracking.Decrypt`

If we refer back to the UTxO accounting specifications, we see that the only
predicate we need on addresses is something in the form of:

```hs
isOurs :: Address -> Bool
```

Neverthless, the specifications were written with a **single account model** in
mind. So in our case, we need a little more information on the address: we need
to know to which account and which wallet it is attached to.

```hs
isOurs :: Address -> Maybe (WalletId, AccountId)
```

In the current design, we need the address and the derivation passphrase
derived from the wallet private key to decrypt the address' derivation path (cf
the above section about Addresses structure). 


### Compare Public Keys against Addresses

> - `checkPubKeyAddress` from `Pos.Core.Common.Address`

When a transaction is verified by a node, the node compares the transaction's
witness public key with the address it takes funds from by comparing it with
the address' root.  They should match. 

# Ed25519-BIP-44 

## Motivation 

BIP-0044 Multi-Account Hierarchy for Deterministic Wallets is a Bitcoin
standards defining a structure and algorithm to build a hieararchy tree of keys
from a single root private key.

It it built upon
[BIP-0032](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki) and
is a direct application of
[BIP-0043](https://github.com/bitcoin/bips/blob/master/bip-0043.mediawiki).  It
defines a common representation of addresses as a multi-level tree of
derivations:

```
m / purpose' / coin_type' / account' / change / address_index
```

Paths with a tild `'` refer to BIP-0032 hardened derivation path (meaning that
the private key and passphrase are required to derive children). This leads to
a couple of interesting properties:

1. New addresses (change or not) can be generated from account's public keys
   only.
1. The derivation of addresses is done sequentially / deterministically. 
1. If an account private key is compromised, it doesn't compromise other
   accounts. 

This allows for external keystores and off-loading of key derivation to some
external source such that a wallet could be tracking a set of accounts without
the need for knowing private keys. This approach is discussed more in details
below. 

> NOTE:  
> One other important aspect is more of a security-concern. The introduction of
> such new address scheme makes it possible to change the underlying derivation
> function to a new better one with stronger cryptographic properties. This is
> rather ad-hoc to the structural considerations above, but is still a major
> motivation.

## Differences with Cardano Address

Because BIP-44 public keys are generated in sequence, there's no need anymore
to maintain a derivation path in the address attributes (incidentally, this
will also make addresses more private). Instead, we can generate pools of
addresses up to a certain limit (called address gap) for known accounts and
look for those addresses dring block application. 

In addition, the derivation method can be changed to use the new ed25519
implementation along the way. We then end up with two kind of Cardano
addresses:


| Address V1 (Initial)                                     | Address V2 (Icarus / Yoroi)                             |
| ---                                                      | ---                                                     |
| Uses ed25519@V1 (buggy) curve impl for derivation        | Uses ed25519@V2 curve impl for derivation               |
| Has a derivation path attribute                          | Has no derivation path attribute                        |
| New address indexes are random                           | New address indexes are sequential                      |
| Need root private key and passphrase to create addresses | Need only parent account public key to create addresses |
| Root keys are obtained from 12-word mnemonic phrases     | Root keys are obtained from 15-word mnemonic phrases    | 

Although the idea behind the BIP-44 protocol is to be able to have the wallet
working in a mode where the wallet doesn't know about the private keys, we still 
do want to preserve compatibility with the existing address scheme (which can't 
work without knowing private keys). 

This leaves us with three operational modes for a wallet:

- Compatibility Mode with private key: In this mode, addresses are derived
  using the wallet root private key and the classic derivation scheme. New address
  indexes are generated randomly.

- Deterministic Mode without private key: Here, we review the definition of a 
  wallet down to a list of account public keys with no relationship whatsoever
  from the wallet's point of view. New addresses can be derived for each account
  at will and discovered using the address pool discovery algorithm described in
  BIP-44. Public keys are managed and provided from an external sources.

- Deterministic Mode with private key: This is a special case of the above. In
  this mode, the wallet maintain the key hierarchy itself, and leverage the
  previous mode for block application and restoration. 

Those operational modes are detailed in more depth here below. Note that we'll 
call _external wallets_ wallets who don't own their private key. 

## Differences with BIP-44

In BIP-44, new derivation paths are obtained by computing points on an elliptic
curve where curve parameters are defined by secp256k1. Cardano's implementation
relies on ed25519 for it provides better properties in terms of security and 
performances. 

## Operations

Operations stated above need to work with both classic addresses and the new
derivation schemes.  Let's see what are the implications of introducing
addresses à la BIP-44 for each of them


### Create an Address

- Address indexes are now created in sequence from the last known address

- Users should be warned if they try to create more addresses than the address gap. 
  We may also simply forbid it by default.

- We only need the parent account's public key; the wallet root private key isn't 
  needed anymore.


### Sign a Transaction

This can't be achieved without the corresponding address private key. When the
private key is owned by the wallet, there's not much change in the process
apart from choosing the right ed25519 implementation. This imply that this
information should be somewhat available in the wallet or corresponding account
and passed onto the `deriveLvl2KeyPair` function.

When the private key isn't owned, the signing has to happen offline and the API
can provide such capabilities.


### Identify whether an Address is ours

This is probably trickiest one. We used to decrypt the address payload and rely
on this potentially wrong information. Here, we'll have to keep track of all
known addresses within a certain range and for each account. Roughly, it boils
down to a set of tuples:

```
(address hash, account ix, address ix)
```

When there's a matching hash with an address, we know the corresponding account
and address index and can compute the new known addresses if we're within the
gap limit (see BIP-44). So this is slightly more complicated than the current
behavior but still rather manageable without introducing too much complexity. 
Note that it would make sense to just rely on this discovery mode even when the
private key is known. 

### Compare Public Keys Against Addresses

Basically, this involves recomputing the address root hash from the public key
and comparing it to the correspond address. Since we won't in practice change 
the address structure, it should be possible to compare new cardano addresses
without any change here.


# Milestones

## Requirements

1. - [ ] New `Address` _mustn't_ have any `derivationPath` payload.
1. - [ ] The API _must_ support creation and restoration of wallets from a list of public keys.
1. - [ ] The API _must_ support creation and restoration of wallets with 15-word mnemonic phrases. These wallets are assumed to use the new address derivation scheme.
1. - [ ] Wallets _mustn't_ use hybrid address schemes. A wallet is either using the classic scheme or the new one.
1. - [ ] Wallets created from Yoroi _must_ be compatible with Cardano Wallet.
1. - [ ] Wallets created from Daedalus _must_ be compatible with Cardano Wallet.
1. - [ ] `Address` underlying structure _shouldn't_ be modified.
1. - [ ] Wallets created from Cardano Wallet _can_ be compatible wit Yoroi and Daedalus (modulo which address scheme they use).
1. - [ ] Address pool gap _may_ be part of a wallet definition, defaulting to 20.

## Estimation

Here under are given some rough time estimation in man/day. Please acknowledge
that those are purely informative and might be adjusted as we refine the
underlying stories.

Also, note that from an historical experience, the wallet team isn't usually
able to work 100% on tasks as various issues and requests pops in during
development not necessarily related to the wallet but that get tackled by the
wallet team anyway.

This makes schedule a bit hard to establish in practice.

## A. Finalize Hardware Wallets Implementation

Before moving on to anything, there are a few gotchas we need to tackle related
to the hardware wallets. This includes cleaning up a few things from wallet-new
types but also define a proper structure to host external wallets. We may want
to define the `addressGap` at the wallet level and remove anything unecessary
(like the spending password and corresponding update date). 

### Main U/S ( man/day)

**(2 man/day)** Review and Design API for external wallets  
　　　　　　　　　　　　　　|  
　　　　　　　　　　　　　　|  
　　　　　　　　　　　　　　v  
**(1 man/day)** Stub handlers with dummy implementation   
　　　　　　　　　　　　　　|  
　　　　　　　　　　　　　　|  
　　　　　　　　　　　　　　v  
**(5 man/day)** Implement / Review creation of external wallets from a list of public keys  
　　　　　　　　　　　　　　|  
　　　　　　　　　　　　　　|  
　　　　　　　　　　　　　　v  
**(5 man/day)** Implement / Review creation and validation of unsigned transactions for external wallets  
　　　　　　　　　　　　　　|  
　　　　　　　　　　　　　　|  
　　　　　　　　　　　　　　v  
**(12 man/day)** Implement / Review restoration of external wallets


## B. Address Pool Algorithm

In order to answer the `isOurs` question, we would require to track addresses
in pool with respect of some gap. The corresponding algorithm is described as
part of BIP-44
(https://github.com/bitcoin/bips/blob/master/bip-0044.mediawiki#account-discovery)
and Vincent's refinement document.  This module can be fairly agnostic to what
the derivation scheme is and can be provided with the derivation functions and
gam limit. It's really about applying the algorithm and defining some sort of
in-memory structure to track addresses and their corresponding accounts.


### Main U/S (10 man/day)

**(10 man/day)** Design and implement a module to keep track of pool of addresses  


## C. BIP-44 

A few functions in cardano-sl need to now accept which derivation scheme to use
explicitly.  We ought to trust callers to select the right derivation scheme. 


### Main U/S ( man/day)

**(3 man/day)** Design module to which implement (ed25519)BIP-44 toolset to derive, sign with and verify keys  
　　　　　　　　　　　　　　|   
　　　　　　　　　　　　　　|  
　　　　　　　　　　　　　　v  
**(10 man/day)** Implement (ed25519)BIP-44 module according to previous design


## D. External Wallet / Fully Owned Wallet Unification

**(5 man/day)** Extend wallet definition to support Icarus' addresses.  
　　　　　　　　　　　　　　|  
　　　　　　　　　　　　　　|  
　　　　　　　　　　　　　　v  
**(2 man/day)** Allow creation and validation of unsigned transaction for normal wallets.  
　　　　　　　　　　　　　　|  
　　　　　　　　　　　　　　|  
　　　　　　　　　　　　　　v  
**(10 man/day)** Support restoration of Icarus' style wallets alongside classic wallets.


# Annexes

| Link | Description | 
| --- | --- |
| [BIP-0032](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki) | Bitcoin proposal about Hierarchical Deterministic Wallets |
| [BIP-0044](https://github.com/bitcoin/bips/blob/master/bip-0044.mediawiki) | Bitcoin proposal about Multi-Account Hierarchy for Deterministic Wallets |
| [CIP-Scheme In Address](https://github.com/input-output-hk/cardano-sl/blob/develop/docs/proposals/csl-2104-crypto-scheme-changes-in-address.md) | Interesting read to understand classic address scheme | 
| [CIP-0004-Short Addresses](https://github.com/input-output-hk/cardano-specs/blob/master/proposals/0004-ShortAddresses.md) | Interesting read to understand downsides of classic scheme and possible evolutions | 
| [Sequential Derivation Scheme](https://drive.google.com/file/d/15hjAoZ-IPeex71SPVsuHKk6MCOhE5XsQ/view) | Draft from Vincent inspired by BIP-44 with extra inputs |
| [Alfredo's  grooming](https://gist.github.com/adinapoli-iohk/1059c383c3c956a99150be297c7e0c75) | Implementation ideas about moving forward |
