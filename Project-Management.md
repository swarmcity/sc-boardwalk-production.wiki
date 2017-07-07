A technical style will be applied with a “measure twice cut once” ethos
 
### Sprints
All sprints are to complete a story. Each story is limited to a single page/view.

Each story is split into:
1. Page component
2. Display component/s
3. Data component/s 

[Components Types](https://github.com/swarmcity/sc-boardwalk-production/wiki/Components-Types)

Each sprint is built on a branch from master which results in a minor tagged release.

### Names
names for all the components, component properties, css selector names, mixin names and function names and arguments names.

### Times
Sprint times are determined with poker cards for each component. The total time for each component spread over days is the sprint time.

### Tidy-up
If unit testing is falling behind or CSS is getting bloated a mini tidy up sprint will be inserted, this will often fall over a weekend and it is a good opportunity for new contributors to get involved.

### Issues
Issues are first discussed and approved on github before development.
Once approved, an issue branch is created with the same name and number as the issue
The dev who completes the issue assigns the Pull Request (PR) to another dev to install, check and approve.
Before merging all PR are built and deployed to staging, tested then merged.
 
### Testing
All tests are divided into Page, Display & Data

* Linting is tested with ESlint to the google standard 
* Continuous integration is checked with [Travis CI](https://travis-ci.org/swarmcity/sc-boardwalk-production/branches) and must pass before merging any branch
* All public and private data methods for data components need automated tests with 100% coverage
* Data components are tested with native promises 
* All automated unit test are written in [Chai’s Assert](http://chaijs.com/api/assert/)
* Testing on mobile should be conducted on as many devices as possible check out [Broswer Stack](https://www.browserstack.com)
* Before releasing a new version on Swarm.city, it goes to a group of testusers. Anyone can sign up to become a tester in slackchannel [testersignup] (https://swarmcity.slack.com/messages/C3QHWAYKH/convo/G5N8W912L-1499423154.890432/)

