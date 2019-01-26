# Building, Running and Testing a wallet node connected to mainnet

## Building the `cardano-wallet` server

```
$ stack build cardano-wallet:cardano-wallet-server

# macOS
$ stack build cardano-wallet:cardano-wallet-server --ghc-options=-optl-Wl,-dead_strip_dylibs
```

## Running the node:

```
$ cd cardano-wallet
$ stack exec -- cardano-wallet-server   \
    --configuration-file              ../cardano-sl/lib/configuration.yaml  \
    --configuration-key               mainnet_dryrun_full   \
    --db-path                         ../state-mainnet/db   \
    --node-id                         wallet-node   \
    --node-tls-ca-cert                ./state-integration/tls/edge/ca.crt   \
    --node-tls-client-cert            ./state-integration/tls/edge/server.crt   \
    --node-tls-key                    ./state-integration/tls/edge/server.key  \
    --system-start                    $(($(date +%s) +10))   \
    --topology                        ./topology-examples/testnet.yaml   \
    --wallet-address                  127.0.0.1:8090   \
    --wallet-db-path                  ../state-mainnet/wallet-db   \
    --wallet-node-api-address         127.0.0.1:8080 \
    --tlsca                           ./state-integration/tls/edge/ca.crt  \
    --tlskey                          ./state-integration/tls/edge/server.key \
    --tlscert                         ./state-integration/tls/edge/server.crt \
    --rebuild-db \
    --wallet-rebuild-db
```

Notes:

* we use the `configuration-key` for staging in this example (mainnet_dryrun_full)
* the "tls" options reuse already generated TLS server certificates for edge node, but can be generated once again with `cardano-sl-tools` (see "Generating TLS certs and mnemonics")
* we set `--db-path` to a directory of choice. Here, we will have node and wallet dbs persistence (the former one can be specified by `--wallet-db-path`
* when using `--rebuild-db` and `--wallet-rebuild-db` we urge to start from scratch with node and wallet db persistence, respectively. If we omit any of these options than the respective database will start on top of what was already persisted.

If all is well, now one should be able to querry wallet API:

```
$ cd cardano-wallet
$ curl https://127.0.0.1:8090/api/v1/wallets --cert ./state-integration/tls/edge/client.pem --cacert ./state-integration/tls/edge/ca.crt
```

## Generating new TLS certs and mnemonics

TLS certificates can be generated using :

```
$ cd cardano-sl
$ stack build cardano-sl-tools
# macOS
$ stack build cardano-sl-tools --ghc-options=-optl-Wl,-dead_strip_dylibs

$ stack exec cardano-x509-certificates -- --server-out-dir ../tls-files --clients-out-dir ../tls-files -k default -c lib/configuration.yaml
```

After that we can point to the directory with client and server certs (above `../tls-files`) and use it in "Running the node" (server and ca in running the `cardano-wallet-server`, and client and ca when calling wallet API)

Mnemonics (needed for example when creating wallet) can be generated using :

```
$ cd cardano-sl
$ stack build cardano-sl-tools
# macOS
$ stack build cardano-sl-tools --ghc-options=-optl-Wl,-dead_strip_dylibs

$ stack exec cardano-generate-mnemonic
```

## Testing wallet-node attached to mainnet setup

Starting wallet and node attached to mainnet can be realized by calling :
```
$ cd cardano-wallet
$ stack exec -- cardano-wallet-server   \
    --configuration-file              ../cardano-sl/lib/configuration.yaml  \
    --configuration-key               mainnet_dryrun_full   \
    --db-path                         ../state-mainnet/db   \
    --node-id                         wallet-node   \
    --node-tls-ca-cert                ./state-integration/tls/edge/ca.crt   \
    --node-tls-client-cert            ./state-integration/tls/edge/server.crt   \
    --node-tls-key                    ./state-integration/tls/edge/server.key  \
    --system-start                    $(($(date +%s) +10))   \
    --topology                        ./topology-examples/testnet.yaml   \
    --wallet-address                  127.0.0.1:8090   \
    --wallet-db-path                  ../state-mainnet/wallet-db   \
    --wallet-node-api-address         127.0.0.1:8080 \
    --tlsca                           ./state-integration/tls/edge/ca.crt  \
    --tlskey                          ./state-integration/tls/edge/server.key \
    --tlscert                         ./state-integration/tls/edge/server.crt \
    --rebuild-db \
    --wallet-rebuild-db
```

Both node and wallet db are empty and the node starts from scratch to sync with mainnet (see Fig 1).

![Fig. 1. The situation when the new node and wallet start from scratch](Building-Running-and-Testing-a-wallet-node/TestingWalletNode1a.png)

Fig. 1. The situation when the new node and wallet start from scratch

Node starts to build its database (persisted in )
