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


# Address Derivation à la BIP-44