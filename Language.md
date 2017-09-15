The page allows the user to change language, thepage is made up from a title and and multiple rectangular buttons stacked one on top of another

* **File Name: page-language.html**
* **_Route_: /language**

![Languuage - Mobile](http://i.imgur.com/cGiPQ1g.png)
[Invision](https://projects.invisionapp.com/d/main#/console/11405131/241435502/preview)

![Languuage - Desktop](http://i.imgur.com/9CrwZMX.png)

***
This page contains:

* **X-mark - Esc (grey4, size & positioning the same as on stop-signup)**
     * Routing:[Welcome](https://github.com/swarmcity/sc-boardwalk-production/wiki/Welcome)

* **Bodytext (body-default):** 'Choose a language'

* **`<display-language buttons>`**

***

Extra non-visible design-info:
* Sticky header. Contains of the x-mark and the bodytext. Header has the same bg as the total page.
* On desktop, align all elements towards the left
* `<display-language buttons>` is 100% width, but in the component itself, the btns should have a width of 80vw, and a maxwidth of 375px.

***

Page specific transitions:

#### Welcome > Language  (2 animations)
*  (_Language_) slide over of language-bg:
    * from: {'transform':'translateY(-100%)'};
    * to:  {'transform':'translate(0)'};
    * duration: 300
    * bezier curve: bezier(0.177,0,0.086,1)

*  (_Language_) slide over and fade-in of elements on language-page:
    * from: {'translateY':'-25%'; 'opacity':'0' };
    * to:  {'translate':'0'; 'opacity':'1' };
    * duration: 300
    * bezier curve: bezier(0.177,0,0.086,1)

[Check out the video: 'Animation: Welcome to Language'](https://youtu.be/6m-jKn0P3OA)


#### Language > Welcome  (2 animations)
*  (_Language_) slide out of language-bg:
    * from: {'translate':'0'};
    * to:  {'translateY':'-100%'};
    * duration: 300
    * bezier curve: bezier(0.177,0,0.086,1)

*  (_Language_) slide out and fade-in of elements on language-page:
    * from: {'translate':'0'; 'opacity':'1' };
    * to:  {'translateY':'-25%'; 'opacity':'0' };
    * duration: 300
    * bezier curve: bezier(0.177,0,0.086,1)

[Check out the video: 'Animation: Welcome to Language'](https://youtu.be/6m-jKn0P3OA)
