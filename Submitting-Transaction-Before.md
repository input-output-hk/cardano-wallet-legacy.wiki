# Submission layer in wallet-new

When active wallet is instantiated both wallet diffusion and passive wallet are initialized and tracked inside.
Passive wallet layer comes with API call methods and wallet state. Here, `_walletSubmission` is included.
The corresponding action diagram presented in Fig. 1 shows high level view of entity relations that
are important for understanding submission layer. Other aspects of wallet not contributing to the
comprehension of the submission mechanism are ommited here.

![Fig. 1. The relation of activate wallet, submission layer and infra](Submitting-transaction-Before/DiagramAction1.png)

`apiServer` takes responsibility for updating infra diffusion when periodically triggered `tick` function returns.
`_walletSubmission` is part of the passive wallet state and is shared with dedicated submission layer thread that invokes
`tick`. The submission layer is accountable also for managing pending transactions, eviction and choosing which ones are going
to land in the current or future slots. The transactions chosen to be sent are injected into diffusion layer - here node-to-node
communication takes place.


The detailed call flow when `pay` is invoked is presented in Fig. 2.

![Fig. 2. The `pay` API call](Submitting-Transaction-Before/PayCommunicationDiagram1.png)

Upon `pay` call the transaction is constructed and new pending call updates `_wallets` which constitutes acid state DB.
If DB updating proves successfull then the result is submitted to `_walletSubmission`. As this data is shared with `SubmissionLayer` thread the periodically
invokes `tick` function works on the updated pending set and returns the set of transactions upper layers will need to drop, the
transactions to be sent and the new `WalletSubmission` value. The transactions to be sent are pushed to diffusion layer.
It is mediated by `WalletDiffusion` of active wallet value.

For information how submission layer relates to wallet spec refer to [Section 10](Relating-the-Wallet-Specification-to-Cardano#section-10---transaction-submission)
