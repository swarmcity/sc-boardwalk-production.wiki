This component will render according to in what state the deal is in: we can determine this state by answering these questions:

1. Are there replies on this request? _(array of replies is present)_
2. Did the current user reply on this deal? _(pubkey current user = pubkey of one of the replier)_
3. Is a provider selected? _(pubkey provider is present)_
4. Is the current user the selected provider? _(pubkey provider = pubkey current user)_
5. Did the provider accept the deal? _(tx-hash of provider-funds on escrow is present)_
6. Did the seeker payout the deal? _(tx-hash of payout is present)_

* **File Name: display-dealstate-detail.html**
* **Appears on: [Detail](https://github.com/swarmcity/sc-boardwalk-production/wiki/detail)**

***

Based on the answers a state is determined. Each state contains each own specific set of elements:

////// 
### STATE: openrequest-noreplies:
1. no | 2. no | 3. no | 4. no | 5. no | 6. no

![dealstate - open request no replies](https://i.imgur.com/ri9K1gu.png)

* **txt (small-light, grey2):** "No replies yet"
* **(CLICKABLE) Icon button (reply, blue):** tapping this button will lead to 'openrequest-replying'


////// 
### STATE: openrequest-withreplies:

![dealstate - open request with replies](https://i.imgur.com/SVXzyRb.png)

1. yes | 2. no | 3. no | 4. no | 5. no | 6. no
* **repeater of replies:** > Each reply contains:
    * avatar of replier
    * timestap of reply (small-light, grey2)
    * Username + SWR of the current hashtag (small-bold, blue)
    * Reply-msg (small-light, grey4) + txt "for" (small-bold, grey4) + counteroffer (small-bold, grey4) 
* **(CLICKABLE) Icon button (reply, blue):** tapping this button will lead to 'openrequest-replying'


////// 
### STATE: openrequest-replying:

![dealstate - openrequest - replying](https://i.imgur.com/QBJ8wqQ.png)

1. yes/no | 2. no | 3. no | 4. no | 5. no | 6. no > this state is shown when the reply-btn is stapped in one of the two previous states. It will always be the result of the clicking-action, the interface never has to show this state based just on the questions.
* blabla
* blabla

////// 
### openrequest-ireplied:
1. yes | 2. yes | 3. no | 4. no | 5. no | 6. no
* **repeater of replies:** > Each reply contains:
    * avatar of replier
    * timestap of reply (small-light, grey2)
    * Username + SWR of the current hashtag (small-bold, blue)
    * Reply-msg (small-light, grey4) + txt "for" (small-bold, grey4) + counteroffer (small-bold, grey4) 
* **NO REPLY-BTN**

////// 
### providerselected-improvider:

![dealstate - providerselected-improvider](https://i.imgur.com/AkuoVdP.png)

1. yes | 2. yes | 3. yes | 4. yes | 5. no | 6. no
* blabla
* blabla

////// 
### providerselected-imnotprovider:

![dealstate - providerselected-imnotprovider](https://i.imgur.com/5xbHMhl.png)

1. yes | 2. yes | 3. yes | 4. no | 5. no | 6. no
* **txt (body-default, grey4):** {{seeker}} already selected a provider for this request. 

////// 
### providerselected-dealinprogress:

![dealstate - providerselected-imnotprovider](https://i.imgur.com/1WcWSf4.png)

1. yes | 2. no | 3. yes | 4. no | 5. no | 6. no
* **txt (body-default, grey4):** {{seeker}} already selected a provider for this request. 


////// 
### provideraccepted-improvider:
1. yes | 2. yes | 3. yes | 4. yes | 5. yes | 6. no
* blabla
* blabla

////// 
### provideraccepted-imnotprovider:
1. yes | 2. yes | 3. yes | 4. no | 5. yes | 6. no
* blabla
* blabla

////// 
### provideraccepted-dealinprogress:
1. yes | 2. no | 3. yes | 4. no | 5. yes | 6. no
* blabla
* blabla

////// 
### dealpayed:
1. yes | 2. yes/no | 3. yes | 4. yes/no | 5. yes | 6. yes > When a deal is payed out, it will always look the same. It doesn't matter in this fase if the current user replied or not or if he was the selected provider or not. 
* blabla
* blabla


***