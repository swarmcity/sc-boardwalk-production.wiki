![display-geolocation](http://i.imgur.com/jcbrTUj.png)

This component is used when the user agrees on enabling location services.

* **File Name: display-geolocation.html**
* **Appears on: [Language](https://github.com/swarmcity/sc-boardwalk-production/wiki/Language)**

***

This component contains:

* **Big icon button, V-mark blue**
* **`<data-utility id="utility"></data-utility>`** (non-visible)
* **`<data-local-storage id="storage"></data-local-storage>`** (non-visible)

***

What happens technically on click:

* Get the users location
* change it into a geohash
* check if the user has an account
* add the location to the acocunt
