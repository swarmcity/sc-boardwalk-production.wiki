This page is the place where the user can find all information/options involving balances (SWT/ETH/...). 

* **_Route:_ /my-wallet**
* **File Name: my-wallet.html**

![Walletview - mobile](https://i.imgur.com/VBL9t79.png)
![Walletview - desktop](https://i.imgur.com/BxgPGQZ.png)


[> clickmodel in Invision](https://projects.invisionapp.com/d/main#/console/11599889/255494581/preview)

***
This page contains:

* **(CLICKABLE) X-mark - Esc (grey2)**
     * _Routing:_ back where you came from
* **SWT balance (main-title1,yellow)**
* **Dollar comparison (body-bold,yellow)**
* **ETH balance (body-detail,grey3)**
* **line**
* `<display-transaction-status>`
* **line**
* `<display-transaction-history>`
* **line**
* **(CLICKABLE) pubkey (small-light, grey3)** > tapping this will show the keys, see Extra Non-visible Design info for more
* **(CLICKABLE) link (blue):** "show my keys" > tapping this will show the keys, see Extra Non-visible Design info for more

***

Extra non-visible design-info:
* On desktop, align all elements to the left
* `<display-transaction-status>` carries a lot of functionality of this page, check [the component page display-transaction-status](https://github.com/swarmcity/sc-boardwalk-production/wiki/display-transaction-status/)
* Check [the component page display-transaction-status](https://github.com/swarmcity/sc-boardwalk-production/wiki/display-transaction-history/) for more info on `<display-transaction-history>`
* Tapping the pubkey or the link "show my keys" will change the view: it will show the full public key, an X-mark, and a link(grey4) that says "Show private key". If you tap the X-mark, this view closes again and goes back to the default view (as seen on the screenshots). If you tap the link  "Show private key", the full private key is also visible (as well as the full public key, which was already visible), and the X-mark is still visible to close the keys. Video t.b.d.