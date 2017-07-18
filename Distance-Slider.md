`<display-distance-slider distance="{{distance}}">`

* The component will have a text link "Filter List" that will toggle if the slider is shown when the text link is pressed...

     * Make a call to `<data-local-storage id="storage">` with this.$.storage.accountExists() 
     * This returns the account object, which will have a location or be false
     * If it's false send the user to location/ with `this.path = 'location/'`
     * Make the account object available with this.account as we will need it in routing thats detailed below

![](http://i.imgur.com/EN7MgKA.png)

* The filter enables the user to set a geographical range to filter items expressed in km or miles range. 

* The slider is divided into 6 increments:
- 0.5 km
- 1 km
- 10 km
- 100 km
- 1000 km
- Worldwide

* Clicking here will open a slider that allows the user to select a distance. As the user changes the slider, the list of hashtags will change instantly.