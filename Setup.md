🚧 Setup required per your environment  👷‍♂️

## Table of contents
- [Private Key Generation](#private-key-generation)
- [Infura](#infura)
- [Ubuntu](#ubuntu)
  - [yarn](#yarn)
  - [nvm](#nvm)
  - [build-essential](#build-essential)
  - [Python](#python)
- [macOS](#macos)
- [Windows](#windows)
  - [Prepping Node 11.X](#prepping-node-11x)

# Private Key Generation
This step is only required for the public testnet (seriously, try the local testnet first!), the local testnet works with default accounts which are already set up in the default `.env` file and with the accounts that Ganache automatically credited for you.

1. Navigate to [Vanity ETH](https://vanity-eth.tk/) to quickly create a `testnet` Ethereum key pair value. 
2. Scroll to the bottom, click `generate`
3. Click to show and access the `private key` value
4. Copy both the public address and private key into the `.env` file - make sure to prefix both address and private key with `0x` (the vanity generator does not do this)ˆ
```
    "fundAccountEthAddress": "YOUR_ETHEREUM_ADDRESS",
    "fundAccountPrivateKey": "YOUR_PRIVATE_KEY"
```

Now either visit the [Kovan faucet](https://gitter.im/kovan-testnet/faucet#) or the [Ropsten facuet](https://faucet.ropsten.be/) to get some free testnet Ether or send yourself some from another account. If you do not have the address associated with the private key in your `.env` file, you can use tools such as [MyEtherWallet](https://www.myetherwallet.com/access-my-wallet) to get the address from a private key.

Note: it is heavily recommended to **NOT** use this account for mainnet ether as the private key is stored unencrypted in a text file! For development purposes only!

# Infura

1. Navigate to [Infura](https://infura.io) to create a new account or login with your existing account.
2. If you're not already, navigate to your `Dashboard`
3. Create a new project (near the top mid of the webpage) and name it `Hopr`
4. Save your `Project ID` (aka API Key)

# Ubuntu
These instructions were tested for Ubuntu 18.04 but might work for other versions in a similar fashion.

## yarn
Install [yarn](https://yarnpkg.com/lang/en/docs/install/#debian-stable)
```
# curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
# echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
# sudo apt update && sudo apt install yarn -y
```
You can ensure that yarn is available
```
# yarn -v
1.21.1
```

## nvm
Install [nvm](https://github.com/nvm-sh/nvm#install--update-script)
Make sure to get the latest version from the link above as this might not be the latest version:
```
# curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.2/install.sh | bash
```
Now close the console and open it again and check if nvm is working
```
# nvm --version
0.35.2
```

## build-essential
Install the build-essential which contains various dependencies required to build HOPR:
```
apt install build-essential -y
```

## Python
Install Python
```
apt install python -y
```

# macOS

Required software packages:
* XCode Command-Line Tools
* Git
* solc (Solidity Compiler)

Open a terminal and run `xcode-select --install` and/or follow these [instructions](https://railsapps.github.io/xcode-command-line-tools.html) to install the XCode Command-line tools.

```
$ xcode-select --install
```

Install the package manager [Brew](https://brew.sh/)

```
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

Install Git and solc (the Solidity compiler) and optionally NVM, the Node.js Version Manager
```
$ brew install git 
$ brew install solidity
# optional:
$ brew install nvm
```


# Windows

The following Windows setup goes faster when using [Chocolatey](https://chocolatey.org/) (a Windows Package Manager).

Required software packages:
* Git
* Node (using [NVM](https://github.com/coreybutler/nvm-windows) to install and manage node versions)
* Windows Build Tools
* Visual Studio Code (recommended or your IDE of choice)
* solc (Solidity Compiler)

1. Install: [Chocolatey](https://chocolatey.org/install)
2. Install [solc](https://www.codeooze.com/blockchain/solc-hello-world/)
3. Install [VS Code](https://code.visualstudio.com/download)

Open up PowerShell or cmd:

4. Run: `choco install git.install`
5. Run: `choco install nvm` 
6. Run: `nvm install 11`
7. Run: `nvm use 11`

Verify node is working via: `node --version`.

Note: You may have to restart cmd/Powershell or refresh your environment (`refreshenv`) in between the steps above.

## Prepping Node 11.X

8. Run: `npm install --global windows-build-tools`
9. Run: `npm install --global yarn`

At this point, `yarn install` should run successfully. 

Follow the rest of the steps located in the [README](../#get-hopr) to run Hopr