# Miscellaneous

<details>
  <summary>How do I write a question in this FAQ?</summary>

  Use the `<details>` and `<summary>` html tags. The `<summary>` are nested inside the `<details>` tag
  and the question goes within the `<summary>` tag as a body. The answer goes below, and can contain any
  arbitrary markdown or HTML supported / allowed by GitHub. This produces a nice, readable output.

  e.g.
  ```html
    <details>
      <summary>What is love?</summary>

      Baby don't hurt me.
    </details>
  ```
</details>

# Wallet Backend Specifications

<details>
  <summary>Where do the various notations come from?</summary>

  Like often in Maths, notations are described within the context of the paper with some a priori hypotheses. For the
Wallet Backend specifications, the notation is inspired from the [Z notation](https://en.wikipedia.org/wiki/Z_notation) in a slightly more lightweight form.
</details>

<details>
  <summary>What is <code>dom</code> from <strong>Lemma 2.1</strong></summary>

  There are multiple occurrences in the spec of expressions like: `(dom u ∩ ins) ◃ u`. The meaning of `dom u` isn't quite clearly defined anywhere but refers to the set of keys from the mapping defined by `u: txin ↦ txout`. Hence,
`dom u` refers to all `txin` available in `u`.

  In Haskell, this translates to:

  ```hs
  class Dom a where
    type DomElem a :: *
    dom :: a -> Set (DomElem a)

  newtype UTxO = UTxO (Map TxIn TxOut)

  instance Dom UTxO where
    type DomElem UTxO = TxIn
    dom (UTxO utxo)   = Set.fromList $ Map.keys utxo
  ```
</details>

<details>
    <summary>How do I interpret <code>(Ix -> TxOut)</code> in the definition of <code>Tx</code> in fig. 1?</summary>

In the current wallet implementation it corresponds to <code>NonEmpty TxOut</code>.
</details>

<details>
  <summary>Are we going to update the formal specification?</summary>

**Question**: Some elements of the specification are written
according to the current wallet implementation. Can we simplify the
formal spec so that it will match the new new wallet implementation?
</details>


# Address Derivation à la BIP-44

<details>
  <summary>Are we going to support the old Random derivation scheme forever?</summary>

  Short answer: yes. Though, we don't necessarily have to support a full set of features for wallets using an old derivation scheme in order to encourage users to migrate to the sequential scheme (a.k.a BIP-44). Most probably, we will forever have to support the old derivation scheme and a few features like tracking of the wallet UTxO and balance, and, allowing funds to be migrated to a wallet using the sequential scheme.
</details>

# Coin selection

<details>
  <summary>Number of transaction outputs > number available UTxO ?</summary>

From [Coin Selection](Coin-Selection#multi-output-transactions):
> Cardano only allows a given UTXO to cover at most one single transaction output. As a result, when the number of transaction outputs is greater than the number of available UTXOs, the API returns a 'UTXONotEnoughFragmented' error.

**Question**: I don't understand. A transaction would often have two outputs (one for a change address) and a single input (UTxO).
</details>

<details>
  <summary>What is the security issue with re-using addresses?</summary>

Relating to [Grouping policy](Coin-Selection#grouping-policy).

**Question**: I would like to clarify the actual security issue with re-using addresses. Is it a privacy issue, so that addresses belonging to the same wallet cannot be associated with each other? I'm guessing it is, because by using all coins at an address, and making the change amount roughly equal to the transaction amount, then it's difficult to determine which transaction output is the change address. Are there any other security issues with re-using addresses?
</details>
