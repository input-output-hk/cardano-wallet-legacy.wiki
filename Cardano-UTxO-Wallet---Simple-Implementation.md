```hs
{-# LANGUAGE LambdaCase         #-}
{-# LANGUAGE StandaloneDeriving #-}
{-# LANGUAGE TupleSections      #-}
{-# LANGUAGE TypeFamilies       #-}

{-
  This implementation is a "Dummy" but valid implementation of a
  UTxO Wallet according to (part of) the Formal Specification for a
  Cardano Wallet.

  It covers the basic model and rollbacks but leaves out parts related
  to performance considerations (i.e.  prefiltering, caching balance,
  minimum balances and tracking metadata), to capture the essence of
  UTxO accounting.

  Note also that the specification is written with a single-account model
  in mind, so 'Wallet' here corresponds roughly to 'Account' in Cardano's
  implementation.
-}


module Cardano.Wallet.UTxO.Simple where

import           Data.List.NonEmpty (NonEmpty (..))
import           Data.Map.Strict    (Map)
import           Data.Set           (Set, (\\))

import qualified Data.Map.Strict    as Map
import qualified Data.Set           as Set


--
-- PRIMARY TYPES
--

data TxId
deriving instance Eq TxId
deriving instance Ord TxId


data Ix
deriving instance Eq Ix
deriving instance Ord Ix


data Addr
deriving instance Eq Addr
deriving instance Ord Addr


newtype Coin coin = Coin coin
deriving instance Eq coin => Eq (Coin coin)
deriving instance Ord coin => Ord (Coin coin)

instance Semigroup coin => Semigroup (Coin coin) where
  (Coin a) <> (Coin b) = Coin (a <> b)

instance Monoid coin => Monoid (Coin coin) where
  mempty  = Coin mempty
  mconcat = foldr (<>) mempty

 -- Refining 'coin' to () here just to ease type signatures
type Coin' = Coin ()


--
-- COMPLEX TYPES
--

--
class Dom a where
  type DomElem a :: *
  dom :: a -> Set (DomElem a)


type TxIn  = (TxId, Ix)
type TxOut = (Addr, Coin')

newtype UTxO = UTxO (Map TxIn TxOut)
  deriving (Eq, Ord)

instance Semigroup UTxO where
  (UTxO a) <> (UTxO b) = UTxO (a <> b)

instance Monoid UTxO where
  mempty  = UTxO mempty
  mconcat = foldr (<>) mempty

instance Dom UTxO where
  type DomElem UTxO = TxIn
  dom (UTxO utxo)   = Set.fromList $ Map.keys utxo


newtype Tx = Tx (Set TxIn, Map Ix TxOut)
  deriving (Eq, Ord)

type Block   = Set Tx
type Pending = Set Tx


--
-- IMPLEMENTATION SPECIFIC FUNCTIONS
--

-- Assumed to be 'effectively' injective (2.1 UTxO-style Accounting)
txid :: Tx -> TxId
txid =
  error "How to compute a 'unique' identifier from a Transaction (e.g. hashing)?"

-- This only satistfies for single-account model
addressIsOurs :: Addr -> Bool
addressIsOurs =
  error "How to tell whether an address is ours?"


--
-- TX MANIPULATION
--

txin :: Tx -> Set TxIn
txin (Tx (ins, _)) =
  ins

txins :: Set Tx -> Set TxIn
txins =
  Set.unions . Set.map txin

txutxo :: Set Tx -> UTxO
txutxo =
  Set.foldr' (<>) (UTxO mempty) . Set.map utxo
 where
  utxo :: Tx -> UTxO
  utxo tx@(Tx (_, outs)) =
    UTxO $ Map.mapKeys (txid tx,) outs

txoutsOurs :: Set Tx -> Set TxOut
txoutsOurs =
  Set.unions . Set.map txoutOurs
 where
  txoutOurs :: Tx -> Set TxOut
  txoutOurs (Tx (_, outs)) =
    Set.filter (addressIsOurs . fst) $ Set.fromList $ Map.elems outs


--
-- UTXO MANIPULATION
--

-- ins⊲ u
restrictedBy :: UTxO -> Set TxIn -> UTxO
restrictedBy (UTxO utxo) =
  UTxO . Map.restrictKeys utxo

-- ins⋪ u
excluding :: UTxO -> Set TxIn ->  UTxO
excluding (UTxO utxo) =
  UTxO . Map.withoutKeys utxo

-- u ⊳ outs
restrictedTo :: UTxO -> Set TxOut ->  UTxO
restrictedTo (UTxO utxo) outs =
  UTxO $ Map.filter (`Set.member` outs) utxo

-- a ⊆ b
isSubsetOf :: UTxO -> UTxO -> Bool
isSubsetOf (UTxO a) (UTxO b) =
  a `Map.isSubmapOf` b

balance :: UTxO -> Coin'
balance (UTxO utxo) =
  mconcat $ map snd $ Map.elems utxo

changeUTxO :: Pending -> UTxO
changeUTxO pending =
  let
    ours = txoutsOurs pending
    ins  = txins pending
  in
    (txutxo pending `restrictedTo` ours) `restrictedBy` ins

updateUTxO :: Block -> UTxO -> UTxO
updateUTxO b utxo =
  let
    utxo' = txutxo b `restrictedTo` txoutsOurs b
    ins   = txins b
  in
    (utxo <> utxo') `excluding` ins

updatePending :: Block -> Pending -> Pending
updatePending b =
  let
    isStillPending ins = Set.null . Set.intersection ins . txin
  in
    Set.filter (isStillPending (txins b))


--
-- WALLET
--

newtype Wallet = Wallet (UTxO, Pending)

type Checkpoints = NonEmpty Wallet

instance Semigroup Wallet where
  (Wallet (u1, p1)) <> (Wallet (u2, p2)) =
    Wallet (u1 <> u2, p1 <> p2)

instance Monoid Wallet where
  mempty  = Wallet (mempty, mempty)
  mconcat = foldr (<>) mempty


availableBalance :: Wallet -> Coin'
availableBalance =
  balance . availableUTxO

availableUTxO :: Wallet -> UTxO
availableUTxO (Wallet (utxo, pending)) =
  utxo `excluding` txins pending

totalUTxO :: Wallet -> UTxO
totalUTxO wallet@(Wallet (_, pending)) =
  availableUTxO wallet <> changeUTxO pending

totalBalance :: Wallet -> Coin'
totalBalance =
  balance . totalUTxO


--
-- WALLET MANIPULATIONS
--

applyBlock :: Block -> Checkpoints -> Checkpoints
applyBlock b (Wallet (utxo, pending) :| checkpoints) =
  invariant applyBlockSafe "applyBlock requires: dom (utxo b) ∩ dom utxo = ∅" $
    Set.null $ dom (txutxo b) `Set.intersection` dom utxo
 where
  applyBlockSafe =
    Wallet (updateUTxO b utxo, updatePending b pending) :| checkpoints

newPending :: Tx -> Checkpoints -> Checkpoints
newPending tx (wallet@(Wallet (utxo, pending)) :| checkpoints) =
  invariant newPendingSafe "newPending requires: ins ⊆ dom (available (utxo, pending))" $
    Set.null $ txin tx \\ dom (availableUTxO wallet)
 where
  newPendingSafe =
    Wallet (utxo, pending <> Set.singleton tx) :| checkpoints

rollback :: Checkpoints -> Checkpoints
rollback = \case
  Wallet (_, pending) :| Wallet (utxo', pending') : checkpoints ->
    Wallet (utxo', pending <> pending') :| checkpoints
  checkpoints ->
    checkpoints


--
-- HELPERS
--

invariant :: a -> String -> Bool -> a
invariant next msg predicate =
  if predicate then next else error msg
```