# ApplyingBlocks-Rollback-After-Refactoring (Byron era)


**Executive summary**
*We aim to cut off two wallet-node couplings that are present from the point of view of applying blocks and rollback (a) NodeStateAdaptor which brings the node state to the wallet's scope, and (b) shared state that allows the respective callbacks.*
*We will utilize node-to-node mechanism of dissemination when it comes to new block and rollback. As the wallet and diffusion layer components are bound to stay stitched together, these same ways of getting blocks and rollback used in node-to-node communication can be used on the level of wallet to realize block application and rollback*



See Fig. 1 for high level view of how wallet and node decoupling will look like in Byron era. In Shelley era solution we can opt for direct talking with `ouroboros-network` layer of the node.

![Fig. 1. Component view of the wallet and trusted node](ApplyingBlocks-Rollback-After-Refactoring-Byron/ComponentDiagramByron.png)

Fig. 1. Component view of the wallet and trusted node

The wallet component has diffusion layer component inside that is able to communicate with the trusted node. Trusted node engages in node-to-node communication with other nodes. The diffusion layer can deliver both blocks and other needed by wallet information. Because of that the following steps are prosposed to tackle the wallet decoupling:
- (step 1) Add API call to diffusion layer, that takes header and returns all blocks on top of it, `getNewBlocks`. Internally it will use `getBlocks`
           Add worker that calls the trusted node periodically for new blocks using diffusion layer.
           Compare coupled solution results with new one during integration tests.
- (step 2) Integrate with BListener's method `applyBlock` to new mechanism
- (step 3) Repeat step 1&2 (here `stichToFork`) with rollback.
- (step 4) Remove readerT env sharing. After this step, there should be no coupling from using `MonadBListener`.
- (step 5) Identify all `NodeStateAdapter` consumers in the code, use diffusion layer to get node state and revisit all occurences. Presumably, `getState` should be introduced in the diffusion layer API
           After this step the second coupling of the wallet and node will be removed.
- (step 6) Add abstraction layer on top of diffusion layer in such a way that it will survive Shelley era.
- (step 7) Introduce `bench-show` and understand if we should not somehow optimise `getNewBlock` and `getState`, by, for example, minimazing round trips
