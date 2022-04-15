# 12 word phrase, public key and private key

<p align="justify">In principle crypto coins deal with 3 things. With respect to wallets there is a secret 12 word phrase to set up a wallet. Inside of a wallet it is common practice to deal with public keys as well as with private keys.</p>

<p align="justify">The public key is the account number and the private key is the personal identification number. Sometimes secret 12 word phrase and private key are interchangeable.</p>

# Tezos Methodology

<p align="justify">The methodology of Tezos is a little bit different, as expected from what most people believe to know.</p>

<p align="justify">Working with Tezos the following wording is used. Tezos works with mnemonics, secret keys, public keys, public key hashes and public keys.</p>

<p align="justify">The Tezos secret key is the Wallet private key and the Tezos public key hash is the Wallet public key.</p>

# Tezos Implicit Accounts

<p align="justify">Tezos addresses can start with tz1, tz2 or tz3. The scripts deal only with the tz1 addresses at the moment.</p>

# Tezos and Mutez

<p align="justify">The Tezos subunit is 0.000001 Mutez. This influences the number of possible places after the decimal point of Tezos.</p>

<p align="justify">In the blockchain the balance is stored as raw string without seperator. Dividing a number by 1000000 results the balance which is 1 Mutez.</p>

# Mainnet vs. Testnets

<p align="justify">The scripts are written, that they can used in the Tezos Mainnet, directly. If you like, change the network constant and use them in another net.</p>

# User Cases

## 12 word passphrase vs. private key

<p align="justify">Let' say a 12 word passphrase of a wallet is given. Then the secret key as well as the public key can be calculated. Both can be compared with the public and private key from the Tezos wallet inside. Do they match, the wallet is using the 12 word passphrase for calculation, otherwise they use a 'secret' method.</p>

## Short vs. long private keys

<p align="justify">Using the scripts a short Tezos private key (secret key) can be determined from the long or full Tezos private key and vice versa.</p>

## Tezos delegation

<p align="justify">There is a long list of bakers which can be found on different locations in the web. When we are dealing with wallets the wallet decided which baker can be used for baking. With a Python oneliner, this can be done from the command line interface. You need PyTezos installed, your private key and the Tezos address of a baker of your choice.</p>

**To be cont'd ...**