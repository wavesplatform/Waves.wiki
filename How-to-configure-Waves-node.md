
### [How to configure Waves node](How-to-configure-Waves-node)

1. Set _walletSeed_ and _apiKeyHash_ in waves-testnet.json to the empty string
2. Run node `waves waves-testnet.json`
3. When you asked 'Please type your wallet seed or type Enter to generate random one' press Enter
4. After node ran go to http://127.0.0.1:6869 and call `/wallet/seed` http get method
5. Write down your seed value. This is you _walletSeed_.
6. Decide what api_key you want and call `/utils/hash/secure` http method to calculate _apiKeyHash_
7. Write down your _apiKeyHash_
8. Call `/scorex/stop` http get method to stop node
9. Put your walletSeed and apiKeyHash values into waves-testnet.json
