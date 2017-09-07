Combined with the [UX philosophy](https://github.com/swarmcity/sc-boardwalk-production/wiki/User-Experience), the elements below express the visual style of Swarm City. Find the css-information in each specific topic.

* [Colours](#Colours)
* [Typography](#typography)
* [Icons](#icons)
* [Interface elements](#interface-elements)
* [Animations](#animations)

***

## Colours 
Swarm City style uses several colours to form its brand identity. The primary and secondary tones are most decisive, the additional colours are used only for small details / icons / copy.

![All Swarm City colors](http://i.imgur.com/XJJSQKB.png)

**Primary tone**
* sc-yellow: #EFD96F
* sc-blue: #24B1FF

**Secondary tone**
* sc-green: #7AD69C
* sc-red: #F55858
* sc-grey4: #333333

**Additional colours**
* sc-white: #FAFAFA
* sc-grey1: #F2F2F2
* sc-grey2: #BFBFBF
* sc-grey3: #666666
* sc-green2: #23B460
* sc-red2: #D0021B


****

## Typography 
Below is a list of all typographic styles used in Swarm City (with their according mixin). They all use the [Montserrat-font](https://fonts.google.com/specimen/Montserrat). They can each be used in left-, right- or center alignement. A color will be added in the specific mixin of that display/page.

![H1 in Montserrat](http://i.imgur.com/ahkCxQz.png)

`@apply(--main-title1);`
* font-family: Montserrat;
* font-weight:700;
* font-size: 35px;
* letter-spacing: 0;
* line-heig`ht: 36px;


![H2 in Montserrat](http://i.imgur.com/lVXQcJr.png)

`@apply(--main-title2);`
* font-family: Montserrat;
* font-weight:700;
* font-size: 28px;
* letter-spacing: 0;
* line-height: 36px;



![H3 in Montserrat](http://i.imgur.com/ZwCtIQf.png)

`@apply(--main-title3);`
* font-family: Montserrat;
* font-weight:700;
* font-size: 26px;
* letter-spacing: 0px;
* line-height: 32px;



![H4 in Montserrat](http://i.imgur.com/LsYFLIT.png)

`@apply(--main-title4);`
* font-family: Montserrat;
* font-weight:700;
* font-size: 22px;
* letter-spacing: 0;
* line-height: 27px;



![body in Montserrat](http://i.imgur.com/tk1eFoI.png)

`@apply(--body-default);`
* font-family: Montserrat;
* font-weight:300;
* font-size: 16px;
* letter-spacing: 0;
* line-height: 19px;



![body-bold in Montserrat](http://i.imgur.com/TUCbFM6.png)

`@apply(--body-bold);`
* font-family: Montserrat;
* font-weight:700;
* font-size: 16px;
* letter-spacing: 0;
* line-height: 19px;



![body-detail in Montserrat](http://i.imgur.com/n3poh49.png)

`@apply(--body-detail);`
* font-family: Montserrat;
* font-weight:200;
* font-size: 20px;
* letter-spacing: 0;
* line-height: 24px;



![body-button in Montserrat](http://i.imgur.com/rL7Vcu4.png)

`@apply(--body-detail);`
* font-family: Montserrat;
* font-weight: 700;
* font-size: 18px;
* letter-spacing: 0;
* line-height: 22px;



![small-light in Montserrat](http://i.imgur.com/BGVE78T.png)

`@apply(--small-light);`
* font-family: Montserrat;
* font-weight:300;
* font-size: 12px;
* letter-spacing: 0;
* line-height: 15px;



![small-bold in Montserrat](http://i.imgur.com/V6oZ3nb.png)

`@apply(--small-bold);`
* font-family: Montserrat;
* font-weight:700;
* font-size: 12px;
* letter-spacing: 0;
* line-height: 15px;



![smallest-light in Montserrat](http://i.imgur.com/gbTt4mZ.png)

`@apply(--smallest-light);`
* font-family: Montserrat;
* font-weight:300;
* font-size: 10px;
* letter-spacing: 0;
* line-height: 13px;



![smallest-bold in Montserrat](http://i.imgur.com/Aaecb9C.png)

`@apply(--smallest-bold);`
* font-family: Montserrat;
* font-weight:700;
* font-size: 10px;
* letter-spacing: 0;
* line-height: 13px;

***

## Icons 

Visually all the icons are created with the same feel, using simple shapes and a stroke of one and the same size.

A sprite is used to hold and show all the icons in the app. The icons are created on a grid of 9px squares. There are 3 sizes in which icons will appear: 54x54 (normal) | 36x36 (small) | 18x18 (mini) px. Colours are based on the Swarm City colours.

Following an article by Andreas Norman (https://www.andreasnorman.com/how-to-easily-create-image-sprites-for-retina-displays/), we've made 2 files available: 'SwarmCity-Sprite-normal.png' and 'SwarmCity-Sprite-doublesize.png'.


![Swarm City Sprite](https://i.imgur.com/nFxIWmr.png)

Below you'll find the **coordinates** of each icon on 'SwarmCity-Sprite-normal.png'. (To find the coordinates of 'SwarmCity-Sprite-doublesize.png', just do these x2). They mark the top left corner of the icon. 

### V-mark
* **grey4** X:0px | y:0px
* **blue (normal)** x:0px | y:-54px
* **green (normal)** x:0px | y:-108px
* **red (normal)** x:0px | y:-162px
* **white (normal)** x:0px | y:-216px


### X-mark
* **grey4 (normal)** x:-54px | y:0px
* **grey3 (normal)** x:-54px | y:-54px
* **white (normal)** x:-54px | y:-108px
* **white (small)** x:-144px | y:-234px
* **grey4 (small)** x:-180px | y:-234px
* **grey3 (small)** x:-216px | y:-234px

### Arrow left
* **grey3 (normal)** x:-54px | y:-162px
* **grey3 (small)** x:-180px | y:-198px

### Arrow up (=upload)
* **white (small)** x:-108px | y:-234px

### Logout
* **grey3 (normal)** x:-54px | y:-216px
* **grey3 (small)** x:-216px | y:-198p

### Reply
* **blue (normal)** x:-108px | y:0px
* **grey4 (mini)** x:-270px | y:0px

### Alert
* **blue (normal)** x:-108px | y:-54px

### Plus
* **blue (normal)** x:-162px | y:0px

### Refresh
* **blue (normal)** x:-162px | y:-54px

### Next
* **blue (normal)** x:-216px | y:0px
* **blue (small)** x:-252px | y:-198px

### Image rotate
* **blue (normal)** x:-216px | y:-54px

### Chat
* **blue (normal)** x:-216px | y:-108px

### Eyeball
* **grey4 (small)** x:-180px | y:-162px

### Globe
* **grey4 (small)** x:-216px | y:-162px

### Locationmarker
* **grey4 (small)** x:-252px | y:-162px

### Swarm City logo
* **grey4 _(!size 108x54px)_** x:-108px | y:-108px

### Default avatar
* **grey4 _(!size 72x72px)_** x:-108px | y:-162px

### small-arrow up
* **blue _(small)_** x:-288px | y:-198px
* **grey4 _(small)_** x:-288px | y:-234px


****

## Animations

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



### Page specific transitions:
#### Start > /htg-view-list (3 animations)
* (_Start-page_) yellow part slide-up:
    * from: current Ypos
    * to: -500px Ypos
    * duration: 300
    * bezier curve: bezier(0.42,0,0.58,1)

* (_Start-page_) white part slide-down:
    * from: 
    * to: 
    * duration: 300
    * bezier curve: bezier(0.42,0,0.58,1)

*  (_/htg-view-list-page_) general fade-in of all elements:
    * from: 
    * to: 
    * duration: 300
    * bezier curve: bezier(0.42,0,0.58,1)