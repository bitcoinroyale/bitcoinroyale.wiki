This tutorial explains how to run a Bitcoin Royale network node. Ideally, nodes should be connected to the network for a long time so using a VPS for this purpose is preferable to using your home computer. It's not recommended to place a wallet on the node to avoid having your private key stolen.

## Requirements

This tutorial assumes you're running a recent version of Ubuntu (like 18.04), if you're using a different operating system, consult `doc/build-*.md` in the node [source code](https://github.com/bitcoinroyale/bitcoinroyale).

Minimum hardware requirements are 2GB of RAM, 10GB of free disk space and a broadband internet connection.

## Install prerequisites

```shell
sudo apt-get update
sudo apt-get install build-essential
sudo apt-get install autoconf libtool pkg-config libboost-all-dev libssl-dev libprotobuf-dev protobuf-compiler libevent-dev
```

## Clone the source code

```shell
cd ~
git clone https://github.com/bitcoinroyale/bitcoinroyale
cd ~/bitcoinroyale
```

Choose an open source implementation you trust and be familiar with the codebase. The one used here is the reference implementation from `github.com/bitcoinroyale`

If you don't have git installed run `sudo apt-get install git`

## Build the source code

```shell
./autogen.sh
./configure --disable-wallet --without-gui
make
sudo make install
```

On machines with less than 2GB RAM, compilation of certain files may crash due to an internal compiler error (out of memory). It may be possible to overcome this problem by running:

```shell
./configure CXXFLAGS="--param ggc-min-expand=1 --param ggc-min-heapsize=32768" --disable-wallet --without-gui
```

## Run the node

```shell
broyaled -daemon
```

The node auto-connects to seeds like `seed.bitcoinroyale.org` and `seed-two.bitcoinroyale.org` - if you prefer to use other seeds consult the documentation. 

Notice that the node may take some time to synchronize since it's downloading the entire blockchain.

Command line arguments are similar to `bitcoind` and are shown when running `broyaled -h`

## Communicating with the node

To see general network statistics, run:

```shell
broyale-cli getblockchaininfo
```

To see connected peers, run:

```shell
broyale-cli getpeerinfo
```

To stop the node, run:

```shell
broyale-cli stop
```

Commands are similar to `bitcoin-cli`. To see all available commands run `broyale-cli help` and to get help on a specific command run `broyale-cli help getpeerinfo` 

## Node configuration

```shell
~/.broyale/broyale.conf
```

All command line arguments can be specified inside the configuration file. This is similar to `bitcoin.conf`