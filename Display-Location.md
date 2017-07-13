This component does not display any HTML

`<display-location allowed="{{allowed}}">`

* Allowed returns true or false to signal if the user has approved geolocation 

`<display-location askNow>`

* askNow triggers the browser to request access to geolocation


* Make a call to `<data-location id="location">`
     * this.$.location.allowed() returns true or false
     * this.$.location.askNow() asks the user if we can have access to geolocation and returns true or false
