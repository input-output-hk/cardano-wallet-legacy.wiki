# ApplyingBlocks-Rollback-After-Refactoring (Byron era)


**Executive summary**
*We aim to cut off two wallet-node couplings that are present from the point of view of applying blocks and rollback (a) NodeStateAdaptor which brings the node state to the wallet's scope, and (b) shared state that allows the respective callbacks.*
*We will utilize node-to-node mechanism of dissemination when it comes to new block and rollback. As the wallet and diffusion layer components are bound to stay stitched together, these same ways of getting blocks and rollback used in node-to-node communication can be used on the level of wallet to realize block application and rollback*



See Fig. 1 for high level view of how wallet and node decoupling will look like in Byron era. In Shelley era solution we can opt for direct talking with `ouroboros-network` layer of the node.

![Fig. 1. Component view of the wallet and trusted node](ApplyingBlocks-Rollback-After-Refactoring-Byron/ComponentDiagramByron.png)

Fig. 1. Component view of the wallet and trusted node

The wallet component has diffusion layer component inside that is able to communicate with the trusted node. Trusted node engages in node-to-node communication with other nodes. The diffusion layer can deliver both blocks, the other needed by wallet information will be delivered by node API. Because of that the following steps are proposed to tackle the wallet decoupling:
- (step 1) (a) Utilize 2 API calls of diffusion layer, that takes header and returns all blocks on top of it, [`getBlocks`](https://github.com/input-output-hk/cardano-sl/blob/ba35fa068dff4c0d75d43fc2df1e1c58d6d56ead/infra/src/Pos/Infra/Diffusion/Types.hs#L41-L47) and [`requestTip`](https://github.com/input-output-hk/cardano-sl/blob/ba35fa068dff4c0d75d43fc2df1e1c58d6d56ead/infra/src/Pos/Infra/Diffusion/Types.hs#L56). They have the following types:
```haskell
-- Get all blocks from a set of checkpoints to a given tip.
-- The blocks come in oldest first, and form a chain (prev header of
-- {n}'th is the header of {n-1}th.
getBlocks
   :: NodeId
   -> HeaderHash
   -> [HeaderHash]
   -> m (OldestFirst [] Block)

-- This is needed because there's a security worker which will request
-- tip-of-chain from the network if it determines it's very far behind.
requestTip
    :: m (Map NodeId (m BlockHeader))
```

`requestTip` will give us tip-of-chain of the trusted node, which will be used in `getBlocks`

(b) Add worker that calls the trusted node periodically for new blocks using diffusion layer.

(c) Compare coupled solution results with new one during integration tests.

- (step 2) Integrate with BListener's method `applyBlock` to new mechanism
- (step 3) Repeat step 1&2 (here BListener method is `switchToFork`) with rollback.
- (step 4) Remove readerT env sharing. After this step, there should be no coupling from using `MonadBListener`.
- (step 5) Identify all `NodeStateAdapter` consumers in the code, use node API to get node state and revisit all occurences. Presumably, `getState` should be added in node API. The wallet is expected to call trusted node API to get this information.
           After this step the second coupling of the wallet and node will be removed.
- (step 6) Add abstraction layer on top of diffusion layer in such a way that is bound to survive Shelley era.
- (step 7) Introduce [bench-show](http://hackage.haskell.org/package/bench-show-0.2.2/docs/BenchShow-Tutorial.html) and understand if we should not somehow optimise `getBlock`, `requestTip` and `getState`, by, for example, minimizing round trips. And understand what are the pros and the cons of wallet decoupling in terms of performance.