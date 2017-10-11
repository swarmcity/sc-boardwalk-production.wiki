This component will determine the state of a deal and render itself accordingly.

* **File Name: display-dealstate-detail.html**
* **Appears on: [Deal-detail](https://github.com/swarmcity/sc-boardwalk-production/wiki/deal-detail)**


***

This component will render according to in what state the deal is in: we can determine this state by answering these questions:

1. Are there replies on this request? _(array of replies is present)_
2. Did the current user reply on this deal? _(pubkey current user = pubkey of one of the replier)_
3. Is a provider selected? _(pubkey provider is present)_
4. Is the current user the provider? _(pubkey provider = pubkey current user)_
5. Did the provider accept the deal? _(tx-hash of provider-funds on escrow is present)_
6. Did the seeker payout the deal? _(tx-hash of payout is present)_

Based on the answers a state is determined. Each state contains each own specific set of elements:

### openrequest-noreplies:
1. no | 2. no | 3. no | 4. no | 5. no | 6. no
* blabla
* blabla

### openrequest-withreplies:
1. yes | 2. no | 3. no | 4. no | 5. no | 6. no
* blabla
* blabla

### openrequest-ireplied:
1. yes | 2. yes | 3. no | 4. no | 5. no | 6. no
* blabla
* blabla

### providerselected-imnotprovider:
1. yes | 2. yes | 3. yes | 4. no | 5. no | 6. no
* blabla
* blabla

### providerselected-improvider:
1. yes | 2. yes | 3. yes | 4. yes | 5. no | 6. no
* blabla
* blabla

### provideraccepted-improvider:
1. yes | 2. yes | 3. yes | 4. yes | 5. yes | 6. no
* blabla
* blabla


### dealpayed:
1. yes | 2. yes | 3. yes | 4. yes | 5. yes | 6. yes
* blabla
* blabla


***