#ExpressionEngine & HRS

##History
HRS has used ExpressionEngine mainly because so many people touch the website to add functionality. The usability of this system is mostly to encompass various amount of tech familiary and to streamline the process of adding and editing HRS content.

* Training - Adds Training Dates
* Marketing - Adds Events
* Web Team - Controls Workflow

##Why Not Switch to WordPress? 
At this moment switching the whole system to a wordpress backed system isn't necessary, but possibly in the future. Because wordpress doesn't allow easy access of variables, it is a hindering factor because the marketing, training teams are technically capable of handling various facets of the move. Our connectivity with netsuite is another factor to consider. 

##Web Team & Systems
At this moment the web teams primarily works on macs. That isn't to say that developing on Windows isn't possible, but the examples below will be primarily done on a mac based system. 

###Apps Uses
- Sublime Text 3
- Espresso for Mac
- Github for Mac
- MAMP for Mac
- LiveReload
- ExpressionEngine Local Install

- - -

#Using ExpressionEngine

- [EE Docs](https://ellislab.com/expressionengine/user-guide/)
- [Calendar Plugin](http://www.solspace.com/docs/calendar/)
- [Stash Docs](https://github.com/HawkRidgeSystems/HRS-Main/wiki/Stash)

- [HRS Logging](http://www.hawkridgesys.com/system)

##Editing Content

###Simple Overview (view EE docs for more)
**Channels** (Control sections of the site )

- Banners, Events, News, Products

**Channel Fields**

- Adds the custom fields to categories

**Channel Categories**

- Categories assigned to specific channel



##ExpressionEngine Local Install
Althought we have a testing HRS site, it is a lot more convenient to use a Local installation of ExpressionEngine(EE). 

All of the passwords is shared by marketing.

###Installing
1. Download Local EE Installation (EllisLab Login)
2. Download Production HRS Database (MySQL Login)
3. Download MAMP for Mac 
4. Setup MAMP Local Server with MySql Database
5. Import HRS Database to Local Server
6. Move EE files to MAMP local folder
7. [Install EE](https://ellislab.com/expressionengine/user-guide/installation/installation.html)

This is mostly beneficial for quicker development, but also for SASS based CSS development in combination with LiveReload.






