The page shows the process of creating a new request and will indicate on the state of each step. 

* **_Route:_ /new-request-processing**
* **File Name: new-request-processing.html**

![New request process - mobile](https://i.imgur.com/0Tvc5eZ.png)
![New request process - desktop](https://i.imgur.com/fA6XltG.png)
[> clickmodel in Invision](https://projects.invisionapp.com/d/main#/console/11599889/244956720/preview)

***

This page contains:

* **Title (main-title1,white):** "Your request is being processed."
* **Process-item: txt (bold-default, grey4) + V-mark (small, white)/3dots:** "Create allowance" > Check Extra Non-visible Design-info to see how this should behave. 
* **Process-item: txt (bold-default, grey4) + V-mark (small, white)/3dots:** "Create request" > Check Extra Non-visible Design-info to see how this should behave. 
* **Process-item: txt (bold-default, grey4) + V-mark (small, white)/3dots:** "Sending SWT to deal" > Check Extra Non-visible Design-info to see how this should behave. 

* **(CLICKABLE) next-icon:** > is disabled until the 3 steps are completed.
     * _Route:_ [Hashtag](https://github.com/swarmcity/sc-boardwalk-production/wiki/Hashtag)

***

Extra non-visible design-info:
* On desktop, align all elements towards the left
* Process-item: as described in [New Account Transitions video](https://youtu.be/FkxK89Qu0FQ) at 03:28, the process-items represent the state of that step in the process. It always follows the same structure: a text describes the step and behind that txt, we can see the actual state in a symbol/icon. These are the different states:
     * Default state (= no progress made on this step): the symbol is the V-mark (small, white) in 0.2 opacity
     * In progress (= this step is in progress): we see 3 white dots. The dots are by default 4x4 px, 0.5 opacity and each dot has a right margin of 8px. Each dot in its turn does a small animation, starting with the first, then the second, then the third, then the first again, second, third... looping until the step is completed. The small animation = the dot growing to 6x6 px and getting full opacity.
     * Complete state (= this step is done): the symbol is the V-mark (small, white) in 1 opacity
     * Error state (= something went wrong with this step): the symbol is the X-mark (small, grey4) > more info/video soon