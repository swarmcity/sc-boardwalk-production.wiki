![Display hashtag about - Mobile](http://i.imgur.com/YA3OzJn.png)
![Display hashtag about - Desktop](http://i.imgur.com/Nmn1yDb.png)

[Check out the animation/behaviour!](https://youtu.be/J7-6_A_rv7A)

***
This component will be used to show more info on the current hashtag.

The blue 'i' serve as a toggle for a menu: clicking it makes the menu appear. The menu part is by default hidden. 

* **File Name: display-filter-deals.html**
* **Appears on: [Hashtag](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag)**

***

This component contains:

* **(CLICKABLE) link (--small-bold in blue. With blue 2x dotted underline):** "i" > this changes to a white text on a blue bg when the menu is visible

In the menu (that is default hidden):
* **text (--body-default, grey4):** "This hashtag is maintained by 0x369D787F3EcF4a0e57cDfCFB2Db92134e1982e09. The hashtagcommision is 0.05 SWT."
* **text (--small-light, grey2):** "Contact:"
* **(CLICKABLE) icon 'arrowup':** also toggles the menu (so in his case: closes the menu)

*** 

Extra non-visible design-info:

The 'i' change appearances if the menu is visible. 
When the menu is visible, the deals are is 20% opacity. When you tap outside of the menu, the menu closes.

To make the 'i' align nicely with the hashtag itself (and with 'filter deals'), maybe it is better to split the 'i' and the collapse-menu in two seperate appearances of one component, cfr. the technique used in [Display-Language](https://github.com/swarmcity/sc-boardwalk-production/wiki/Display-Language)
