# Building and Running a wallet node

Build the `cardano-wallet` server

```
stack build cardano-wallet:cardano-wallet-server

# macOS
stack build cardano-wallet:cardano-wallet-server --ghc-options=-optl-Wl,-dead_strip_dylibs
```

Run the node:

``` 
stack exec cardano-wallet-server -- \
    --topology topology-examples/testnet.yaml \
    --configuration-file ../cardano-sl/lib/configuration.yaml \
    --configuration-key mainnet_dryrun_full \
    --db-path ../staging-db \
    --node-tls-ca-cert scripts/tls-files/server.crt \
    --node-tls-key scripts/tls-files/server.key \
    --node-tls-client-cert scripts/tls-files/ca.crt \
    --no-client-auth
```

Notes: 

* for `configuration-file`, we use the cardano-sl config
* we use the `configuration-key` for staging in this example (mainnet_dryrun_full)
* the "tls" options refer to `scripts/tls-files` generated with `cardano-sl-tools` (see "Generating TLS certs")
* `--no-client-auth` disables client-side TLS verification
* we set `--db-path` to a directory of choice so that you only need to syncing with the blockchain once

If all is well, now you should be able to query these two endpoints:

``` 
curl https://localhost:8090/api/v1/node-info
curl https://localhost:8090/docs/v1/index/
```

## Generating TLS certs

Before running the node we need to generate some TLS certs. This is important so
that Daedalus and the node agrees on the https certs and can communicate securely.
Daedalus doesn't support querying the node from plain "http", so this is required,
moreover if you want to enable "client side authentication", but we are not going to
enable client-side auth, so that you can also query the node easily via the
web browser.

We can do this with the `cardano-x509-certificates` tool in `cardano-sl`:

```
stack build cardano-sl-tools
# macOS
stack build cardano-sl-tools --ghc-options=-optl-Wl,-dead_strip_dylibs         

stack exec cardano-x509-certificates -- --server-out-dir ../tls-files --clients-out-dir ../tls-files -k default -c lib/configuration.yaml
```

(Here we are exporting client and server certs to a sibling `tls-files` folder)
