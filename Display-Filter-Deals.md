![Display filter list - Mobile](http://i.imgur.com/ROQUqGX.png)

[Check out the animation/behaviour!](https://youtu.be/unyL07Fven0)

***
This component will be used to filter the deals on a certain hashtag.

The words 'filter list' serve as a toggle for a full filter-menu: clicking it makes the menu appear. The menu-part is by default hidden and will have the actual filter-options (currently only distance). 

* **File Name: display-filter-deals.html**
* **Appears on: [Hashtag](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag)**

***

This component contains:

* **(CLICKABLE) link (--small-bold in grey3. With grey3 2x dotted underline):** "filter deals" > this changes to a white text on a grey4-bg when the menu is visible

In the menu (that is default hidden):
* **text (--body-default, grey2):** "Looking for deals..."
* **text (--body-default, grey4):** "at +/- 150km from your location." > see Extra non-visible design-info for more information
* **Distance slider (paper-slider with the right colours) with icon 'location' in front and icon 'globe' behind**
* **(CLICKABLE) icon 'arrowup':** also toggles the menu (so in his case: closes the menu)

*** 

Extra non-visible design-info:

The words 'filter deals' change appearances if the menu is visible. 

In the menu, the text changes as you change the filter: the part that now says: "at +/- 150km from your location" will change as you move the slider to change the distance-filter. 

When the menu is visible, the deals and plus-button are 20% opacity. When you tap outside of the menu, the menu closes.

(Suggestion: maybe the iron-collapse Polymer component can work for this component? It's easy for showing the menu in the way it is described.)

