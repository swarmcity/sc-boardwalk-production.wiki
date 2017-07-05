Data components always return a promise and are made up of public and private functions, the are only access from display components and are independent of any page.

## Local Account Storage
A component to allow reading and writing of the account object, to and from local storage
### Public Functions

**accountExists()**

    Returns false or the entire account object

**accountSave()**
    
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
    }
***

## Wallet
A component for creating, restoring, encrypting wallets


***

## Web3
A component to interact with geth


## IPFS
A component to interact with IPFS