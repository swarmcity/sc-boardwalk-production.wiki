This component will render in a certain state, according to in what state the (parent-)deal is in.

* **File Name: display-dealstate-detail.html**
* **Appears on: [Detail](https://github.com/swarmcity/sc-boardwalk-production/wiki/detail)**

We can determine this state by answering these questions:

1. Are there replies on this request? _(array of replies is present)_
2. Did the current user reply on this deal? _(pubkey current user = pubkey of one of the replier)_
3. Is a provider selected? _(pubkey provider is present)_
4. Is the current user the selected provider? _(pubkey provider = pubkey current user)_
5. Did the provider accept the deal? _(tx-hash of provider-funds on escrow is present)_
6. Did the seeker payout the deal? _(tx-hash of payout is present)_

This can result in a these possible states:
- [openrequest-noreplies](#openrequest-noreplies)
- [openrequest-withreplies](#openrequest-withreplies)
- [openrequest-replying](#openrequest-replying)
- [openrequest-ireplied](#openrequest-ireplied)
- [providerselected-improvider](#providerselected-improvider)
- [providerselected-imnotprovider](#providerselected-imnotprovider)
- [providerselected-dealinprogress](#providerselected-dealinprogress)
- [provideraccepted-improvider](#provideraccepted-improvider)
- [provideraccepted-imnotprovider](#provideraccepted-imnotprovider)
- [provideraccepted-dealinprogress](#provideraccepted-dealinprogress)
- [dealpayed](#dealpayed)


***

Based on the answers a state is determined. Each state contains each own specific set of elements:

////// 
### openrequest-noreplies:

![dealstate - open request no replies - mobile](https://i.imgur.com/ri9K1gu.png)
![dealstate - open request no replies - desktop](https://i.imgur.com/2sF1WQE.png)

1. no | 2. no | 3. no | 4. no | 5. no | 6. no

* **txt (small-light, grey2):** "No replies yet"
* **(CLICKABLE) Icon button (reply, blue):** tapping this button will lead to 'openrequest-replying'


////// 
### openrequest-withreplies:

![dealstate - open request with replies - mobile](https://i.imgur.com/SVXzyRb.png)
![dealstate - open request with replies - desktop](https://i.imgur.com/9j7OgA0.png)

1. yes | 2. no | 3. no | 4. no | 5. no | 6. no
* **repeater of replies:** > Each reply contains:
    * avatar of replier
    * timestap of reply (small-light, grey2)
    * Username + SWR of the current hashtag (small-bold, blue)
    * Reply-msg (small-light, grey4) + txt "for" (small-bold, grey4) + counteroffer (small-bold, grey4) 
* **(CLICKABLE) Icon button (reply, blue):** tapping this button will lead to 'openrequest-replying'


////// 
### openrequest-replying:

![dealstate - openrequest - replying - mobile](https://i.imgur.com/QBJ8wqQ.png)
![dealstate - openrequest - replying - desktop](https://i.imgur.com/pELD09n.png)

1. yes/no | 2. no | 3. no | 4. no | 5. no | 6. no > this state is shown when the reply-btn is stapped in one of the two previous states. It will always be the result of the clicking-action, the interface never has to show this state based just on the questions.
* **avatar current user**
* **inputfield:** label 'Your reply?'
* **inputfield:** label 'Your amount?' > will be changed later
* **(CLICKABLE) X-mark (normal, grey4):** > when this is tapped, the inputs are cleared and return to previous state
* **(CLICKABLE) Icon-button (V-mark, blue):** > when this is tapped, the reply is process and added to the request (> to state "openrequest-ireplied")


////// 
### openrequest-ireplied:

![dealstate - openrequest-ireplied](https://i.imgur.com/YCqaI1Y.png)

1. yes | 2. yes | 3. no | 4. no | 5. no | 6. no
* **repeater of replies:** > Each reply contains:
    * avatar of replier
    * timestap of reply (small-light, grey2)
    * Username + SWR of the current hashtag (small-bold, blue)
    * Reply-msg (small-light, grey4) + txt "for" (small-bold, grey4) + counteroffer (small-bold, grey4) 
* **NO REPLY-BTN**

////// 
### providerselected-improvider:

![dealstate - providerselected-improvider - mobile](https://i.imgur.com/AkuoVdP.png)
![dealstate - providerselected-improvider - desktop](https://i.imgur.com/Qw5Uzsa.png)

1. yes | 2. yes | 3. yes | 4. yes | 5. no | 6. no

* **Reply of current user:**
    * avatar of current user
    * timestap of reply (small-light, grey2)
    * Username of current user + SWR of the current hashtag (small-bold, blue) of current user
    * Reply-msg (small-light, grey4) + txt "for" (small-bold, grey4) + counteroffer (small-bold, grey4) 
* **blue area:**
    * txt (body-bold, white): "{{seeker}} Sally Singer selected you to make a deal. Do you accept? "
    * (CLICKABLE) X-mark (normal, grey4): > _Route:_ [Stop Deal Accept](https://github.com/swarmcity/sc-boardwalk-production/wiki/stop-deal-accept)
    * (CLICKABLE) Icon-button (V-mark, blue): > _Route:_ [Confirm Deal Accept](https://github.com/swarmcity/sc-boardwalk-production/wiki/confirm-deal-accept)

////// 
### providerselected-imnotprovider:

![dealstate - providerselected-imnotprovider - mobile](https://i.imgur.com/5xbHMhl.png)
![dealstate - providerselected-imnotprovider - desktop](https://i.imgur.com/J1hAgSZ.png)



1. yes | 2. yes | 3. yes | 4. no | 5. no | 6. no
* **txt (body-default, grey4):** "{{seeker}} selected a provider. (body-bold) It's not you."

////// 
### providerselected-dealinprogress:

![dealstate - providerselected-dealinprogress - mobile](https://i.imgur.com/1WcWSf4.png)
![dealstate - providerselected-dealinprogress - desktop](https://i.imgur.com/kU6Oypu.png)

1. yes | 2. no | 3. yes | 4. no | 5. no | 6. no
* **txt (body-default, grey4):** "{{seeker}} already selected a provider for this request." 


////// 
### provideraccepted-improvider:

![dealstate - provideraccepted-improvider - mobile](https://i.imgur.com/h51C5D6.png)
![dealstate - provideraccepted-improvider - mobile](https://i.imgur.com/2s0jHVU.png)

1. yes | 2. yes | 3. yes | 4. yes | 5. yes | 6. no

* **txt (small-light, grey4):** "You accepted"
* **txt (body-bold, grey4):** "You are now in a deal with {{seeker}}."
* **seeker-avatar (40x40px) overlapping with current user avatar (40x40px)**
* **(CLICKABLE) icon babble (normal, blue)** > _Route:_ [Deal Chat](https://github.com/swarmcity/sc-boardwalk-production/wiki/deal-chat)
* **green area**

### clickhere
////// 
### provideraccepted-imnotprovider:

![dealstate - providerselected-imnotprovider - mobile](https://i.imgur.com/5xbHMhl.png)
![dealstate - providerselected-imnotprovider - desktop](https://i.imgur.com/J1hAgSZ.png)

1. yes | 2. yes | 3. yes | 4. no | 5. yes | 6. no
* **txt (body-default, grey4):** "{{seeker}} selected a provider. (body-bold) It's not you."

////// 
### provideraccepted-dealinprogress:

![dealstate - providerselected-dealinprogress - mobile](https://i.imgur.com/1WcWSf4.png)
![dealstate - providerselected-dealinprogress - desktop](https://i.imgur.com/kU6Oypu.png)

1. yes | 2. no | 3. yes | 4. no | 5. yes | 6. no
* **txt (body-default, grey4):** "{{seeker}} already selected a provider for this request."


////// 
### dealpayed:

![dealstate - dealpayed - mobile](https://i.imgur.com/xAjcdZI.png)
![dealstate - dealpayed - desktop](https://i.imgur.com/HIkrKUj.png)

1. yes | 2. yes/no | 3. yes | 4. yes/no | 5. yes | 6. yes > When a deal is payed out, it will always look the same. It doesn't matter in this fase if the current user replied or not or if he was the selected provider or not. 
* **timestamp (small-light, grey4):** > when deal was payed out
* **txt (body-bold, grey4):** "This deal has been completed."
* **seeker-avatar (40x40px)**
* **txt (body-default, grey4):** "{{seeker}} paid {{amount}} SWT to you. Sally Singer gained 5 SWR on {{current hashtag}}."
* **provider-avatar (40x40px)**
* **txt (body-default, grey4):** "{{provider}} received 1 SWT. {{provider}} gained 5 SWR on {{current hashtag}}."
* **(CLICKABLE) link (blue):** "see this on etherplorer"

***