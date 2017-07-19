Css animation are to be limited to transform, translate and opacity 

* Position
     * transform: translate(0px, 0px)

* Scale
     * transform: scale(0px, 0px)

* Opacity
     * opacity: 0.5


* Animations are applied to html as an attribute, not as a class or id. The name always starts with animate, followed by a description of the animation and what is being animated.

`<div {{animation-fadein-heading}}>Welcome to Animations<div>`

* In the CSS we make a selector 

`[fadeIn] {animation-name: fadeIn; animation: fadeIn 2s linear 0.5s 1 normal forwards;}`

Animate for 2s duration, linear timing-function, 0.5s delay, 1 iteration-count, normal direction, forward fill-mode

And now we can specify the keyframes 

```
@keyframes fadeIn {
    0%   {opacity:0;}
    100%  {opacity:100;}
}
```
