# How to use ckb-cli to deploy a contract

**NOTE**: This feature is currently under review: https://github.com/nervosnetwork/ckb-cli/pull/397

## 1. Initialization config
```shell
ckb-cli deploy init-config --deployment-config deployment.toml
```
After the command is executed, we can find the deployment.toml file. Mainly deal with the file afterwards.

## 2. The edit deployment.toml file and generate information
We need to fill in a few items, for example:
```toml
[[cells]]
name = "compact_udt_lock"
enable_type_id = false
location = { file = "compact_udt_lock" }

[[dep_groups]]
name = "my_dep_group"
cells = []

[lock]
code_hash = "0x9bd7e06f3ecf4be0f2fcd2188b23f1b9fcc88e5d4b65a8637b17723bbda3cce8"
args = "0x6023b5ccbd0c60bb02f0fef669cc2ca7d39fdb11"
hash_type = "type"
```

File structure notes
### cells
Cell required for this transaction
#### name
Mark the name of the cells for some future business.

#### enable_type_id
This cells enable type id.

#### location
The field of this cell can be in the chain, or it can be uploaded locally.
* If in local, need incoming ```file```, this field cab be relative path.
* If in chain, need incoming  ```tx_hash``` and ```index```.

Then execute the following command:
```shell
ckb-cli deploy gen-txs \
    --deployment-config ./deployment.toml \
    --migration-dir ./migrations \
    --from-address ckt1qyqxqga4ej7scc9mqtc0aanfesk205ulmvgsl747l8 \
    --sign-now \
    --info-file info.json
```
The parameter ```--from-address``` use the current miner's account. (same afterwards)

### dep_groups
The cells that the transaction depends on. If you don’t need it, don’t remove it.

#### cells
Cells added above.

### lock
The lock script information of the transaction.
Replace with your own lock if you want to unlock deployed cells. Default is secp256k1

## 3. Signature
```shell
ckb-cli deploy sign-txs \
    --from-account ckt1qyqxqga4ej7scc9mqtc0aanfesk205ulmvgsl747l8 \
    --add-signatures \
    --info-file info.json
```


## 4. Apply this transaction
```shell
ckb-cli deploy apply-txs --migration-dir ./migrations --info-file info.json
```

## 5. Start mining

## Note

* After executing apply-txs, you need to start mining to make this transaction take effect.
* If you have configured a proxy, you need to be aware that ckb-cli may fail to access local services through the proxy.
* There may currently be capacity not enough, deposit or mining.