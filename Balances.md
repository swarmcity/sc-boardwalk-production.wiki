This page shows the users balances (ETH, ARC, SWT). When balances are incomplete, the user gets the option to refresh and make the app check the balances again. When balances are good to go, the user gets the option to start the conversion. Since this is a complex page, please check the [Convert ARC to SWT-video](https://youtu.be/iwmocBW0BzE) on how this page behaves.

* **_Route:_ /balances**
* **File Name: balances.html**

**No ARC:**

![Balances, No ARC - mobile](https://i.imgur.com/JXowjwq.png)
![Balances, No ARC - desktop](https://i.imgur.com/cK3SFVR.png)

**No ETH:**

![Balances, No ETH - mobile](https://i.imgur.com/pFUvFCy.png)
![Balances, No ETH - desktop](https://i.imgur.com/bpGzL3T.png)

**Good to go:**

![Balances, allclear - mobile](https://i.imgur.com/yYMgbvW.png)
![Balances, allclear - desktop](https://i.imgur.com/HPDwx6k.png)

[> clickmodel in invision](https://projects.invisionapp.com/d/main#/console/11599889/244956774/preview)

***

This page contains:
* **(CLICKABLE) X-mark (grey3, small):**
     * _Route:_ [Stop Converting](https://github.com/swarmcity/sc-boardwalk-production/wiki/stop-converting)
* **Title (main-title1, grey3b):** "Converting ARC to SWT"

* **Warning Box (ONLY VISIBLE with no ARC or no ETH)**
     * **icon(Alert, blue, normal)**
     * **Bodytext (body-bold, grey4):** > with no ARC: "You don't have ARC in this wallet.  Send ARC you want to convert to your address:"
     * **public key (small-light, grey4)**
     * **link (blue):** "copy address"

* **txt (small-light, grey4):** "Your balances"
* **ARC balance (main-title1, blue)**
* **ETH balance (body-detail, grey4)**

* **(CLICKABLE) Icon Button - blue refresh icon (ONLY VISIBLE with no ARC or no ETH)**
     * Action:_ Checking balances again

* **txt - body-bold, grey4 (ONLY VISIBLE when ARC and ETH are in place):** "The conversion rate is 1:1. You will receive 50 SWT when converting your 50 ARC."

* **(CLICKABLE) Txt Button - blue (ONLY VISIBLE when ARC and ETH are in place):** "convert ARC to SWT"
     * _Route:_ [Conversion](https://github.com/swarmcity/sc-boardwalk-production/wiki/Conversion)


*** 

Extra non-visible design-info:
* Please check the [Convert ARC to SWT-video](https://youtu.be/iwmocBW0BzE) to know how this page should behave!
* on desktop, align all elements to the left
* on desktop, the refresh-btn will appear next to the balance, instead of below




