This component will render in a state, according to in what state the (parent-)deal is in. The seeker of the parent-deal is the current user looking.

* **File Name: display-dealstate-mydetail.html**
* **Appears on: [Detail](https://github.com/swarmcity/sc-boardwalk-production/wiki/detail)**

We can determine this state by answering these questions:

1. Are there replies on my request? _(array of replies is present)_
2. Did I, the seeker, selected a provider yet? _(pubkey provider is present)_
3. Did the provider accept the deal? _(tx-hash of provider-funds on escrow is present)_
4. Did I, the seeker payout the deal? _(tx-hash of payout is present)_

This can result in a these possible states:
- [noreplies](#noreplies)
- [withreplies](#withreplies)
- [selectingprovider](#selectingprovider)
- [providerselected](#providerselected)
- [providerdeclined](#providerdeclined)
- [indeal](#indeal)
- [dealpayed](#dealpayed)


***

Based on the answers a state is determined. Each state contains each own specific set of elements:

////// 
### noreplies:

![dealstate mydeal - no replies - mobile](https://i.imgur.com/uNHHSdt.png)
![dealstate mydeal - no replies - desktop](https://i.imgur.com/dQrDXPN.png)

1. | 2. | 3. | 4. 

* **txt (small-light, grey2):** "No replies yet"
* **(CLICKABLE) Normal txtbutton (red):** "cancel this request"
    * _Route_:[Cancel Request](https://github.com/swarmcity/sc-boardwalk-production/wiki/cancel-request)


////// 
### withreplies:

![dealstate mydeal - with replies - mobile](https://i.imgur.com/bt3BCww.png)
![dealstate mydeal - with replies - desktop](https://i.imgur.com/qrufbMp.png)

1. | 2. | 3. | 4. 

* **(CLICKABLE) repeater of replies:** > Tapping a reply will show this reply in the next state in this component: **selectingprovider**. Each reply contains:
    * avatar of replier (30x30)
    * timestap of reply (small-light, grey2)
    * Username + SWR of the current hashtag (small-bold, blue)
    * Reply-msg (small-light, grey4) + txt "for" (small-bold, grey4) + counteroffer (small-bold, grey4) 
    * Icon 'next' (normal, blue)
* **(CLICKABLE) Normal txtbutton (red):** "cancel this request"
    * _Route_:[Cancel Request](https://github.com/swarmcity/sc-boardwalk-production/wiki/cancel-request)

////// 
### selectingprovider:

![dealstate mydeal - selectingprovider - mobile](https://i.imgur.com/bljnRw3.png)
![dealstate mydeal - selectingprovider - desktop](https://i.imgur.com/i0LS2dn.png)

1. | 2. | 3. | 4. 

* **(CLICKABLE) Icon 'arrow left' (normal, grey4):** > tapping this arrow will unselect this provider and change the state back to the state it came from ('noreplies' OR 'withreplies')
* **Selected reply:**
    * avatar of selected provider (40x40)
    * timestap of reply (small-light, grey2)
    * Username + SWR of the current hashtag (small-bold, blue) of selected provider
    * Reply-msg (body-default !!!, grey4) + txt "for" (body-bold !!!, grey4) + counteroffer (body-bold !!!, grey4) 
* **(CLICKABLE) Big txtbtn (grey4):** "Select " + {{username provider}} ) > tapping this arrow will unselect this provider and go back to the state it came from ('noreplies' OR 'withreplies')


TOT HIEEEERRRR !!!!
////// 
### providerselected-improvider:

![dealstate - providerselected-improvider - mobile](https://i.imgur.com/AkuoVdP.png)
![dealstate - providerselected-improvider - desktop](https://i.imgur.com/Qw5Uzsa.png)

1. | 2. | 3. | 4. 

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