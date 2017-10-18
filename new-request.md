On this page, the user can write down his request and the amount of SWT he wants to offer.

* **File Name: new-request.html**
* **_Route_: /new-request**

![New request Mobile](https://i.imgur.com/cBVRcub.png)
![New request Desktop](https://i.imgur.com/NM5ONx4.png)

[> clickmodel in Invision](https://projects.invisionapp.com/d/main#/console/11599889/244956735/preview)

***
This page contains:

* **inputfield:** > label: "What are you looking for?"
* **inputfield:** > label: "What is your budget?" + txt (body-bold, grey4) "SWT" > SWT on the end of the input
* **txt (small-bold, grey4):** "Total cost: {{total cost (= amount + hashtagfee) }} SWT"
* **txt (small-light, grey4):** "The hashtag fee for #{{current hashtag}} is {{hashtagfee}} SWT. "
* **X-mark (normal, grey4):**
*   * _Route:_ [Hashtag](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag)
* **Icon button - V-mark (normal, blue):**
*   * tapping this will show the password-unlock - after pasword unlock route to [new request processing](https://github.com/swarmcity/sc-boardwalk-production/wiki/new-request-processing)

***

Extra Non-visible Design info:
This page contains some technical components which are not visible:
* Location: Geo Hash
* Hashtag Id: The ID of the hashtag that this request belongs to