This tutorial explains how to run a Bitcoin Royale wallet. Your wallet file contains your private key - keep it safe to avoid theft. It's best to avoid holding wallets on network servers.

## Requirements

Bitcoin Royale is supported like Bitcoin on every major operating system (Linux, OSX, Windows). This tutorial assumes you're running a recent version of Ubuntu (like 18.04), if you're using a different operating system, consult `doc/build-*.md` in the node [source code](https://github.com/bitcoinroyale/bitcoinroyale).

Minimum hardware requirements are 2GB of RAM, 10GB of free disk space and a broadband internet connection.

## Install prerequisites

```shell
sudo apt-get update
sudo apt-get install build-essential
sudo apt-get install autotools-dev automake bsdmainutils python3
sudo apt-get install autoconf libtool pkg-config libboost-all-dev libssl-dev libprotobuf-dev protobuf-compiler libevent-dev libqt4-dev libcanberra-gtk-module
sudo apt-get install libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler libqrencode-dev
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
./configure
make
sudo make install
```

## Run the wallet

```shell
broyale-qt
```

The wallet auto-connects to seeds like `seed.bitcoinroyale.org` and `seed-two.bitcoinroyale.org` - if you prefer to use other seeds consult the documentation.

Notice that the wallet may take some time to synchronize since it's downloading the entire blockchain.

Command line arguments are similar to `bitcoin-qt` and are shown when running `broyale-qt -h`

## Wallet configuration

```shell
~/.broyale/broyale.conf
```

All command line arguments can be specified inside the configuration file. This is similar to `bitcoin.conf`