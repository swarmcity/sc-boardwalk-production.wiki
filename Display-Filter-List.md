![Display filter list - Mobile](http://i.imgur.com/D0Z9Xmm.png)
![Display filter list - Desktop](http://i.imgur.com/VD25o18.png)

**Animation/behaviour:**

https://www.youtube.com/watch?v=iVN0T2N9haU
***
This component will be used to filter the hashtags on hashtaglist.

The words 'filter list' serve as a toggle for a full filter-menu: clicking it makes the menu appear. The menu-part is by default hidden and will have the actual filter-options (currently only distance). 

* **File Name: display-filter-list.html**
* **Appears on: [Hashtag-List](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag-List)**

***

This component contains:

* **(CLICKABLE) link (--small-bold in grey3. With grey3 2x dotted underline):** "filter list" > this changes to a white text on a grey4-bg when the menu is visible

In the menu (that is default hidden):
* **Distance slider (paper-slider with the right colours) with icon 'location' in front and icon 'globe' behind**
* **text (--small-light, grey3):** "Looking for deals at +/- 150km from your location. (0 results)" > see Extra non-visible design-info for more information
* **(CLICKABLE) icon 'arrowup':** also toggles the menu (so in his case: closes the menu)

*** 

Extra non-visible design-info:

The words 'filter list' change appearances if the menu is visible. 

In the menu, the txt below changes as you change the filter: the part that now says: "at +/- 150km from your location" will change as you move the slider and thus change the filter. Also the number of results has to be accurate, and change when the filter has been changed.

When the menu is visible, the hashtaglist itself is 20% opacity. When you tap below the menu (where the hashtaglist is visible), the menu closes.

(Suggestion: maybe the iron-collapse Polymer component can work for this component? It's easy for showing the menu in the way it is described.)


*** 
By Will:

* Make a call to `<data-local-storage id="storage">` with this.$.storage.accountExists() 
* This returns the account object, which will have a location or be false
* If it's false send the user to location/ with `this.path = 'location/'`
* notify the parent if we find the account object or false

*** 
By Will:

* The filter enables the user to set a geographical range to filter items expressed in km or miles range. 

* The slider is divided into 6 increments:
- 0.5 km
- 1 km
- 10 km
- 100 km
- 1000 km
- Worldwide

As the user changes the slider, the list of hashtags or deals will change instantly.
