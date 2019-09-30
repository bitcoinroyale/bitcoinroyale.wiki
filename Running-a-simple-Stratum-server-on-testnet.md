Solo mining with a Stratum server on testnet is useful when forking testnet to test new features and when CPU mining is not powerful enough to mine successfully.

## Install Bitcoin Royale

Instructions in [INSTALL.md](https://github.com/bitcoinroyale/bitcoinroyale/blob/master/INSTALL.md).

## Install CKPOOL

```shell
sudo apt-get install build-essential yasm libpq-dev libgsl-dev autoconf automake libtool
git clone https://github.com/bitcoinroyale/ckpool
cd ckpool
./autogen.sh
./configure --without-ckdb
make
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

## Configure ckpool.conf

The file should be located in `ckpool/src/ckpool.conf`, with the following content:

```json
{
  "btcd": [{
    "url": "127.0.0.1:18332",
    "auth": "bruser",
    "pass": "brpassword",
    "notify": false
  }],
  "btcaddress": "<ADDRESS>",
  "blockpoll": 100,
  "update_interval": 30,
  "mindiff": 1,
  "startdiff": 1
}
```

## Run Bitcoin Royale on testnet

```shell
broyaled -testnet -daemon
broyale-cli -testnet getblockchaininfo
```

Must be connected to at least one node in order to mine.

## Run CKPOOL

```shell
cd ckpool/src
./ckpool -l 7
```

CKPOOL will listen on port 3333 as a `stratum+tcp://` endpoint.

## Test with CPU miner

See CPU miner installation instructions [here](CPU-mining-on-testnet).

```
cd cpuminer-multi
./cpuminer --algo=sha256d -o stratum+tcp://127.0.0.1:3333 -u cpuminer_test -p whatever
```