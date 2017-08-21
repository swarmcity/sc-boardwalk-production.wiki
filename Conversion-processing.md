* Route: /conversion processing
* File Name: conversion-processing.html

The page shows the process of converting and will indicate on the state of each step. 

![](http://i.imgur.com/PMghVCj.png)
[invision](https://projects.invisionapp.com/d/main#/console/11599889/244956720/preview)

* Title
     * White on green background
     * Text: "The conversion is processing."

* Text black
     * "Create allowance"
     * "Sending 50 ARC"
     * "Creating SWT"
     * "Received 50 SWT"

* showing the progress:
     * all steps are visible, next to them a V-mark with 25% opacity. At the bottom, the next-btn is disabled.
     * When a step is in progress, the V-mark is replaced by 3 dots
     * When the step is completed, the 3 dots gets replaced by a full white V-mark. The next-in-line step commences so gets the 3 dots next to it.
     * When all are completed, the btn with the next-symbol is enabled.
     * see identical process https://projects.invisionapp.com/d/main#/console/11599889/244956721/preview

* > Button
     * Disabled as long as the four steps are not done.
     * Route: [Conversion success](https://github.com/swarmcity/sc-boardwalk-production/wiki/conversion-success)

