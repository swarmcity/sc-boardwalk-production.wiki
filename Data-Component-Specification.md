Data components always return a promise and are made up of public and private functions, the are only access from display components and are independent of any page.

## Local Account Storage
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
        language: 'en'
        wallet:{
               publicKey: '0xd988fd8sdfg78sdgf876gdf876dfsgn',
               vault: 'd8w3m47v60d3n47tivjuw74itofmwh249tmfnsyqu73950708lgjfdbxgtw6ekwow3o4i5hrh'
              }
    }
***

## Wallet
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



### Objects
**wallet**

    {
        publicKey: '0xd988fd8sdfg78sdgf876gdf876dfsgn',
        vault: 'd8w3m47v60d3n47tivjuw74itofmwh249tmfnsyqu73950708lgjfdbxgtw6ekwow3o4i5hrh'
    }
***

## Web3
A component to interact with public geth nodes

### Public Functions

**web3EthBalance(publicKey)**

    Returns false or the balance of the token

**web3TokenBalance(publicKey, token)**

    Returns false or the balance of the token

**web3TokenTransfer(fromKey, toKey, privateKey, amount, token)**

    Returns false or the balance of the token

### Private Functions

**_web3Connect**
**_gasPrice**
**_byteLimit**
**_txBuild**
**_txSign**
**_txSend**
**_txNonce**



## IPFS
A component to interact with public IPFS gateways