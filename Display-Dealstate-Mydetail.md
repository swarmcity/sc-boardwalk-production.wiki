This component will render in a state, according to in what state the (parent-)deal is in. The seeker of the parent-deal is the current user looking.

* **File Name: display-dealstate-mydetail.html**
* **Appears on: [Detail](https://github.com/swarmcity/sc-boardwalk-production/wiki/detail)**

We can determine this state by answering these questions:

1. Are there replies on my request? _(array of replies is present)_
2. Did I, the seeker, selected a provider yet? _(pubkey provider is present)_
3. Did the provider accept the deal? _(tx-hash of provider-funds on escrow is present)_
4. Did I, the seeker payout the deal? _(tx-hash of payout is present)_
5. Is this deal of which I am seeker in conflict?
6. Did I resolve the deal by paying out?
7. Is the deal resolved by the hashtagowner?

This can result in a these possible states:
- [noreplies](#noreplies)
- [withreplies](#withreplies)
- [selectingprovider](#selectingprovider)
- [providerselected](#providerselected)
- [providerdeclined](#providerdeclined)
- [indeal](#indeal)
- [dealpaid](#dealpaid)
- [inconflict](#inconflict)
- [conflictresolved](#conflictresolved)
- [conflictresolved-byhashtagowner](#conflictresolved-byhashtagowner)

***

Based on the answers a state is determined. Each state contains each own specific set of elements:

////// 
### noreplies:

![dealstate mydeal - no replies - mobile](https://i.imgur.com/uNHHSdt.png)
![dealstate mydeal - no replies - desktop](https://i.imgur.com/dQrDXPN.png)

1. no | 2. no | 3. no | 4. no | 5. no | 6. no | 7. no 

* **txt (small-light, grey2):** "No replies yet"
* **(CLICKABLE) Normal txtbutton (red):** "cancel this request"
    * _Route_:[Cancel Request](https://github.com/swarmcity/sc-boardwalk-production/wiki/cancel-request)


////// 
### withreplies:

![dealstate mydeal - with replies - mobile](https://i.imgur.com/bt3BCww.png)
![dealstate mydeal - with replies - desktop](https://i.imgur.com/qrufbMp.png)

1. yes | 2. no | 3. no | 4. no | 5. no | 6. no | 7. no  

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

1. yes | 2. no | 3. no | 4. no | 5. no | 6. no | 7. no  

* **(CLICKABLE) Icon 'arrow left' (normal, grey4):** > tapping this arrow will unselect this provider and change the state back to the state it came from ('noreplies' OR 'withreplies')
* **Selected reply:**
    * avatar of selected provider (40x40)
    * timestap of reply (small-light, grey2)
    * Username + SWR of the current hashtag (small-bold, blue) of selected provider
    * Reply-msg (body-default !!!, grey4) + txt "for" (body-bold !!!, grey4) + counteroffer (body-bold !!!, grey4) 
* **(CLICKABLE) Big txtbtn (grey4):** "Select " + {{username provider}} ) > tapping this arrow will unselect this provider and go back to the state it came from ('noreplies' OR 'withreplies')

When the seeker selects the provider, the seeker sends the unique deal ID to the provider, encrypted with the public key of the provider.


////// 
### providerselected:

![dealstate mydeal - providerselected- mobile](https://i.imgur.com/m1PrVxe.png)
![dealstate mydeal - providerselected- desktop](https://i.imgur.com/AEaKXHy.png)

1. yes | 2. yes | 3. no | 4. no | 5. no | 6. no | 7. no  

* **Selected reply:**
    * avatar of selected provider (40x40)
    * timestap of reply (small-light, grey2)
    * Username + SWR of the current hashtag (small-bold, blue) of selected provider
    * Reply-msg (body-default !!!, grey4) + txt "for" (body-bold !!!, grey4) + counteroffer (body-bold !!!, grey4)
* **blue area:**
    * txt (body-bold, white): "You selected {{provider}} to make a deal."
    * txt (small-light, white): "Waiting for {{provider}} to respond."
    * (CLICKABLE) Normal txt button (normal, white): "unselect {{provider}}" > _Route:_ [Unselect Provider](https://github.com/swarmcity/sc-boardwalk-production/wiki/unselect-provider)


////// 
### providerdeclined:

![dealstate mydeal - providerdeclined - mobile](https://i.imgur.com/YS7F3iK.png)
![dealstate mydeal - providerdeclined - desktop](https://i.imgur.com/6AGn4Db.png)

1. yes | 2. yes | 3. no | 4. no | 5. no | 6. no | 7. no 

* **(CLICKABLE) repeater of replies:** > Tapping a reply will show this reply in the next state in this component: **selectingprovider**. Each reply contains:
    * avatar of replier (30x30)
    * timestap of reply (small-light, grey2)
    * Username + SWR of the current hashtag (small-bold, blue)
    * Reply-msg (small-light, grey4) + txt "for" (small-bold, grey4) + counteroffer (small-bold, grey4) 
    * Icon 'next' (normal, blue)

* !!! Except the reply who has just declined !!! > This reply contains:
    * avatar of replier (30x30) - OPACITY 0.5
    * timestap of reply (small-light, grey2) - OPACITY 0.5
    * Username + SWR of the current hashtag (small-bold, blue) - OPACITY 0.5
    * Reply-msg (small-light, grey4) + txt "for" (small-bold, grey4) + counteroffer (small-bold, grey4)  - OPACITY 0.5
    * txt (small-bold, grey4): "{{provider}} declined your deal."

* **(CLICKABLE) Normal txtbutton (red):** "cancel this request"
    * _Route_:[Cancel Request](https://github.com/swarmcity/sc-boardwalk-production/wiki/cancel-request)

////// 
### indeal:

![dealstate mydeal - indeal - mobile](https://i.imgur.com/gDVrgeY.png)
![dealstate mydeal - indeal - desktop](https://i.imgur.com/srECCwV.png)

1. yes | 2. yes | 3. yes | 4. no | 5. no | 6. no | 7. no 

* **txt (small-light, grey4):** "{{provider}} accepted"
* **txt (body-bold, grey4):** "You are now in a deal with {{provider}}."
* **seeker-avatar (40x40px) overlapping with current user avatar (40x40px)**
* **(CLICKABLE) icon babble (normal, blue)** > _Route:_ [Deal Chat](https://github.com/swarmcity/sc-boardwalk-production/wiki/deal-chat)
* **green area:**
    * (CLICKABLE) Big txt button (normal, white): "payout" > _Route:_ [Confirm payout](https://github.com/swarmcity/sc-boardwalk-production/wiki/confirm-payout)


////// 
### dealpaid:

![dealstate mydeal - dealpaid - mobile](https://i.imgur.com/XIYB53v.png)
![dealstate mydeal - dealpaid - desktop](https://i.imgur.com/4n2FedW.png)

1. yes | 2. yes | 3. yes | 4. yes | 5. no | 6. no | 7. no  

* **timestamp (small-light, grey4):** > when deal was payed out
* **txt (body-bold, grey4):** "This deal has been completed."
* **seeker-avatar (40x40px)**
* **txt (body-default, grey4):** "{{seeker}} paid {{amount}} SWT to you. Sally Singer gained 5 SWR on {{current hashtag}}."
* **provider-avatar (40x40px)**
* **txt (body-default, grey4):** "{{provider}} received 1 SWT. {{provider}} gained 5 SWR on {{current hashtag}}."
* **(CLICKABLE) link (blue):** "see this on etherplorer"


////// 
### inconflict:

![dealstate - inconflict - mobile](https://i.imgur.com/TBGBBb9.png)
![dealstate - inconflict - desktop](https://i.imgur.com/SYjwqVw.png)

1. yes | 2. yes | 3. yes | 4. no | 5. yes | 6. no | 7. no

* **txt (body-bold, grey4):** "This deal is ( > red ) in conflict ( < red )."
* **txt (small-light, grey4):** "The hashtagowner is added to your deal."
* **hashtagowner-avatar (40x40px) + seeker-avatar (40x40px) + provider-avatar (40x40px):** > the order is important, also the overlapping.
* **(CLICKABLE) txt (body-bold, blue):** > count of total chatmsgs > _Route:_ [Deal Chat](https://github.com/swarmcity/sc-boardwalk-production/wiki/deal-chat)
* **(CLICKABLE)  chat-icon (blue, normal)** > _Route:_ [Deal Chat](https://github.com/swarmcity/sc-boardwalk-production/wiki/deal-chat)
**grey2-area with (CLICKABLE)  Big btn (green):** "payout" > _Route:_ [Conflict Payout confirm](https://github.com/swarmcity/sc-boardwalk-production/wiki/conflict-payout-confirm)



////// 
### conflictresolved:

![dealstate - conflictresolved by hashtagowner - mobile](https://i.imgur.com/UDczgae.png)
![dealstate - conflictresolved by hashtagowner - desktop](https://i.imgur.com/4PLCYDv.png)

1. yes | 2. yes | 3. yes | 4. no | 5. yes | 6. yes | 7. no

* **timestamp (small-light, grey4):** > when conflict was resolved
* **txt (body-bold, grey4):** "Conflict resolved."
* **seeker-avatar (40x40px)**
* **txt (body-default, grey4):** "You resolved the conflict by paying out the deal. You received {{amount}} SWR on #pioneer."
* **provider-avatar (40x40px)**
* **txt (body-default, grey4):** "{{provider}} was paid 1 SWT. {{provider}} gained 5 SWR on {{current hashtag}}."
* **hashtagowner-avatar (40x40px)**
* **txt (body-default, grey4): "{{hashtagowner}} was involved, but the conflict was resolved by you."
* **(CLICKABLE) link (blue):** "see this on etherplorer"


////// 
### conflictresolved-byhashtagowner:

![dealstate - conflictresolved - mobile](https://i.imgur.com/AQia9Az.png)
![dealstate - conflictresolved - desktop](https://i.imgur.com/v2KM765.png)

1. yes | 2. yes | 3. yes | 4. no | 5. yes | 6. no | 7. yes

* **timestamp (small-light, grey4):** > when conflict was resolved
* **txt (body-bold, grey4):** "Conflict resolved."
* **seeker-avatar (40x40px)**
* **txt (body-default, grey4):** "{{seeker}} was paid {{amount}} SWT. {{seeker}} gained 5 SWR on {{current hashtag}}."
* **provider-avatar (40x40px)**
* **txt (body-default, grey4):** "{{provider}} was paid 1 SWT. {{provider}} gained 5 SWR on {{current hashtag}}."
* **hashtagowner-avatar (40x40px)**
* **txt (body-default, grey4): "{{hashtagowner}} resolved this conflict yesterday, at {{timestamp}}".
* **(CLICKABLE) link (blue):** "see this on etherplorer"


***