Data components always return a promise and are made up of public and private functions, the are only access from display components and are independent of any page. All data components have loading property that always returns a boolean.

# Local Account Storage
A component to allow reading and writing of the account object, to and from local storage
### Public Functions

**accountExists()**

    Returns false or the entire account object

**accountSave(account)**
    
    Returns error or the entire account object

**accountRemove()**

    Returns error or true

### Private Functions
**_read()**
 - Check if local storage is available 
 - Get the storage item by the key name 'SwarmCity'
 - If the key is found parse the value as JSON else return false

**_write(data)** 
 - Check if local storage is available 
 - Stringify the json from the argument
 - Save the string to the key name 'SwarmCity'

**_delete()** 
 - Check if local storage is available 
 - Delete the storage item by the key name 'SwarmCity'

### Objects
**account**

    {
        profileID: 's90s8d09fs8df90s8d90fsf89',
        avatarIPFSHash: 's90s8d09fs8df90s8d90fsf89',
        jobTitle: 'Javascriipt Monkey',
        rep: [{hashtag:123, balance:123}...],
        lastVisitedHashtag: hashtagId,
        visitedHashtags: [hashtagId, hashtagId...],
        language: 'en'
        wallet:{
               publicKey: '0xd988fd8sdfg78sdgf876gdf876dfsgn',
               vault: 'd8w3m47v60d3n47tivjuw74itofmwh249tmfnsyqu73950708lgjfdbxgtw6ekwow3o4i5hrh'
              }
    }
***

# Wallet
A component for creating, restoring, encrypting wallets

### Public Functions

**walletCreate(password)**

    Returns false or the entire wallet object

**walletRestore(backupJSON, password)**

    Returns false or the entire wallet object

**walletChangePassword(password, newPassword)**

    Returns false or the entire wallet object

**walletUnlock(password)**

    Returns false or the privateKey

### Private Functions
**_loadHelpers**
 - load browserified/rollup ("aes-js": "^3.1.0", "owasp-password-strength-test": "^1.3.0")
 - load browserified/rollup "ethereumjs-util": "^5.1.1"

**_encrypt(data, password)**
 - encrypt the data with the password

**_decrypt(data, password)**
 - decrypt the data with the password

**_strengthTest(password, strength)**
 - test the password matches the strength

**_keyTest(data, password)**
 - is the private key well formed


### Objects
**wallet**

    {
        publicKey: '0xd988fd8sdfg78sdgf876gdf876dfsgn',
        vault: 'd8w3m47v60d3n47tivjuw74itofmwh249tmfnsyqu73950708lgjfdbxgtw6ekwow3o4i5hrh'
    }
***

# Web3
A component to interact with public geth nodes

### Public Functions

**web3EthBalance(publicKey)**

    Returns false or the balance of the token

**web3TokenBalance(publicKey, token)**

    Returns false or the balance of the token

**web3TokenTransfer(fromPublicKey, toPublicKey, privateKey, amount, token)**

    Returns false or the balance of the token

### Private Functions

**_web3Connect**
 - connect to the first provider from provider array

**_web3TestConnect**
 - test providers health
 - if health check fails connect to next in array

**_gasPrice**
 - get the gas price

**_byteLimit(string, maxBytes)**

**_txBuild(nonce, toPublicKey, gasPrice, amount)**

**_txSign(rawTx, privateKey)**

**_txSend(signedTx)**

**_txNonce(publicKey)**

### Objects
**providers**

    [{
        provider: 1,
        name: 'etherscan',
        apiCalls:[
                  {
                  name:'balance', 
                  method: 'GET', 
                  url: 'https://api.etherscan.io/api'
                  params: 'module=account&action=balance'
                  }
                  ]
    }]

# IPFS
A component to interact with public IPFS gateways

### Public Functions

*postFile(base64)**

    Returns Error or IPFS Hash

*postObject(JSON)**

    Returns Error or IPFS Hash

*getFile(IPFSHash)**

    Returns Error or Base64

*getObject(IPFSHash)**

    Returns Error or Object