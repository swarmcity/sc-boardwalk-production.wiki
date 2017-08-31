![Display filter list - Mobile](http://i.imgur.com/ohIHCAS.png)
![Display filter list - Desktop](http://i.imgur.com/3qbbrP6.png)

[Check out the animation/behaviour!](https://youtu.be/iVN0T2N9haU)

***
This component will be used to filter the hashtags on hashtaglist.

The words 'filter list' serve as a toggle for a full filter-menu: clicking it makes the menu appear. The menu-part is by default hidden and will have the actual filter-options (currently only distance). 

* **File Name: display-filter-list.html**
* **Appears on: [Hashtag-List](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag-List)**

***

This component contains:

* **(CLICKABLE) link (--small-bold in grey3. With grey3 2x dotted underline):** "filter list" > this changes to a white text on a grey4-bg when the menu is visible

In the menu (that is default hidden):
* **text (--body-default, grey2):** "Looking for hashtags..."
* **text (--body-default, grey4):** "at +/- 150km from your location." > see Extra non-visible design-info for more information
* **Distance slider (paper-slider with the right colours) with icon 'location' in front and icon 'globe' behind**
* **(CLICKABLE) icon 'arrowup':** also toggles the menu (so in his case: closes the menu)

*** 

Extra non-visible design-info:

* The words 'filter list' change appearances if the menu is visible. 
* In the menu, the text changes as you change the filter: the part that now says: "at +/- 150km from your location" will change as you move the slider to change the distance-filter. 
* When the menu is visible, the hashtaglist itself is 20% opacity. When you tap outside of the menu, the menu closes.
* On desktop, all elements stay in the same place, and the 100% width also stays. Only the padding left and right changes to 10vw each.
* (Suggestion: maybe the iron-collapse Polymer component can work for this component? It's easy for showing the menu in the way it is described.)


*** 
(By Will:)

* Make a call to `<data-local-storage id="storage">` with this.$.storage.accountExists() 
* This returns the account object, which will have a location or be false
* If it's false send the user to location/ with `this.path = 'location/'`
* notify the parent if we find the account object or false

*** 
(By Will:)

* The filter enables the user to set a geographical range to filter items expressed in km or miles range. 

* The slider is divided into 6 increments:
- 0.5 km
- 1 km
- 10 km
- 100 km
- 1000 km
- Worldwide

As the user changes the slider, the list of hashtags or deals will change instantly.
