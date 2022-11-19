# Smart contract
## how to build a custom smart contract manually (only if what you want to do with build command from an massa-sc-toolkit initialized project and it's not complex enough to handle your use case) ?
asc assembly/index.ts --target release --exportRuntime -o build/index.wasm




# Decentralised web 
## Wallets 
### Limitations

Wallets created on Thyra cannot get coins from the faucet on [Discord](https://discord.com/channels/828270821042159636/866190913030193172).


### Workaround

To get coins, you need to create a wallet on Thyra and share your address with a member of the Massa Labs team so that they will send you appropriate number of coins.

Sometimes if you have deployed a website without enough coins, it will break the display of all your websites on your wallet, you should then use a different wallet

### Massa Web3 and thyra

When you use massa-web3 in a website that is uploaded on thyra and you want to access it you have to change in URL : http or https

