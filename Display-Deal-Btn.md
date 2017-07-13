
`<display-deal-btn>` shows a deal and determines the routing when clicked 

![](http://i.imgur.com/JcPgRw4.png)

* Makes a call to <data-local-storage id="storage"> to determine if there is an account on this machine.
     * this.$.storage.accountExists() returns true or false 

* If there is an account Route to X else Route to Y