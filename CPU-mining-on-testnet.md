CPU mining on testnet is useful when forking testnet to test new features.

## Install Bitcoin Royale

Instructions in [INSTALL.md](https://github.com/bitcoinroyale/bitcoinroyale/blob/master/INSTALL.md).

## Install CPU miner

```shell
apt-get install automake autoconf pkg-config libcurl4-openssl-dev libjansson-dev libssl-dev libgmp-dev zlib1g-dev make g++
git clone https://github.com/tpruvot/cpuminer-multi
cd cpuminer-multi
./build.sh
```

## Create address to mine to

```shell
broyale-cli -testnet getnewaddress
```

## Configure broyale.conf

On Linux found at `~/.broyale/broyale.conf`, place the following content:

```
rpcuser=bruser
rpcpassword=brpassword
rpcallowip=127.0.0.1
server=1
listen=1
```

## Run Bitcoin Royale on testnet

```shell
broyaled -testnet -daemon
broyale-cli -testnet getblockchaininfo
```

Must be connected to at least one node in order to mine.

## Run CPU miner

```shell
cd cpuminer-multi
./cpuminer --algo=sha256d --coinbase-addr=<ADDRESS> --url=http://127.0.0.1:18332 --userpass=bruser:brpassword
```

> **Important:** This no longer works exactly as described since segwit is enabled in Bitcoin Royale from the first block and cpuminer-multi does not support segwit. To perform CPU mining, you must use a Stratum server to mediate between the CPU miner and the node. The Stratum server will add segwit support. See instructions [here](https://github.com/bitcoinroyale/bitcoinroyale/wiki/Running-a-Stratum-server-on-testnet).