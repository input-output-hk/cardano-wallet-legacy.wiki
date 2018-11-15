# Submission Layer (Shelley era)

In case of Byron era two kinds of nodes participated in transaction diffusion, nodes with and without wallet. In case of wallet-included node the transaction was submitted in wallet component, then pushed forward with coupled diffusion layer that used infra and networking elements together in order to disseminate the transaction between peers.

In case of Shelley era the wallet will stand on wallet backends and transaction submission is going to be without assumption of diffusion layer coupling.

So we will move from situation as described below to new one that follows afterwards:


## The very essence of what is needed to diffuse transaction in Byron era

In **Byron era** in order to diffuse transaction to the peers the following prerequisites has to be met:
- The hash of the submitted transaction is computed (from `Pos.Crypto.Hashing` in `cardano-sl-crypto`):
```haskell
hash $ taTx txAux
```
- Message content of the submitted transaction is computed (from `Pos.Chain.Txp.TxMsg` in `cardano-sl-chain`)
```haskell
TxMsgContents txAux
```
- The type of message is heeded (from `Network.Broadcast.OutboundQueue.Types` in `cardano-sl-networking`)
```haskell
MsgTransaction OriginSender
```
- Outbound enqueue has to be established and ready to participate
```haskell
networkConfig :: NetworkConfig KademliaParams
mEkgNodeMetrics :: Maybe EkgNodeMetrics

oq :: OQ.OutboundQ EnqueuedConversation NodeId Bucket
oq <- initQueue networkConfig ("diffusion.outboundqueue") (enmStore <$> mEkgNodeMetrics)

enqueue :: EnqueueMsg
enqueue = makeEnqueueMsg logTrace ourVerInfo $ \msgType k -> do
    itList <- OQ.enqueue oq msgType (EnqueuedConversation (msgType, k))
    pure (M.fromList itList)
```

- Having the above values setup one can disseminate using `invReqDataFlowTK` (from `Pos.Infra.Communication.Relay.Logic` in `cardano-sl-infra`)
as is done in (`Pos.Diffusion.Full.Txp`):
```haskell
sendTx :: Trace IO (Severity, Text) -> EnqueueMsg -> TxAux -> IO Bool
sendTx logTrace enqueue txAux = do
    anySucceeded <$> invReqDataFlowTK
        logTrace
        "tx"
        enqueue
        (MsgTransaction OriginSender)
        (hash $ taTx txAux)
        (TxMsgContents txAux)
  where
    anySucceeded outcome =
        not $ null
        [ ()
        | Right (Just peerResponse) <- toList outcome
        , resOk peerResponse
        ]
```

`InvReqDataFlowTK` uses primitives of (in `Node.Conversation` from `cardano-sl-networking`)
```haskell
data ConversationActions body rcv = ConversationActions {
       -- | Send a message within the context of this conversation
       send    :: body -> IO ()

       -- | Receive a message within the context of this conversation.
       --   'Nothing' means end of input (peer ended conversation).
       --   The 'Word32' parameter is a limit on how many bytes will be read
       --   in by this use of 'recv'. If the limit is exceeded, the
       --   'LimitExceeded' exception is thrown.
     , recv    :: Word32 -> IO (Maybe rcv)

       -- | Send raw bytes.
     , sendRaw :: ByteString -> IO ()
     }
```


## The very essence of what is needed to diffuse transaction in Shelley era

In **Shelley era** we will have wallet `Submission` layer talking with node API. We are after:
- decoupling from diffusion layer on the level of wallet
- figuring out how to get info about NodeId of the node the wallet wants to communicate with
- sending message of transaction submission as Haskell client of language agnostic IDL (eg. Thrift)
- receiving message as Haskell/Rust implemented server of the language agnostic IDL
- absorb the message and use `ouroboros-network` capabilities to produce prerequisites needed to move forward

How to `sendTx` in **Shelley era** depends what `ouroboros-network` will look like:
- is it going to maintain `ConversationActions` ?
- is it going to support diffusion layer ? [byron diffusion system](https://github.com/input-output-hk/ouroboros-network/issues/76)
- how mini submission protocol will look like ? [transaction submission protocol](https://github.com/input-output-hk/ouroboros-network/issues/60)
