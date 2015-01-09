The following will show a simple overview of the methods we use at HRS. Please refer to the EE docs for a more indepth coverage. 

#Simple Overview

- **Channels** (Control sections of the site )
  - Controls Banners, Events, News, Products

- **Channel Fields**
  - Adds the custom fields to Channels

- **Channel Categories**
  - Categories assigned to specific channel

<br>

#Channels

> EE CP > Admin > Channel Administration > Channels

This is where you create and administer all of the channels needed to run the website. 

You can edit any of the preferences and group assigments. 

**Short Name** <br>
The banners channel "banners" is assigned the shortname Banners. Thus within a channel entries tag it will be named *channel="banner"*

    {exp:channel:entries channel="banner" limit="10"}
        <h2>{title}</h2>
        {body}
    {/exp:channel:entries}

The above will list out all of the entries within that channel. 

**Group assignments** <br>
Within here you're able to change the Channel Field Group, the status, and categories. 

<br>

#Channel Fields

> EE CP > Admin > Channel Administration > Channel Fields

Here you create field types to be used with the channels. You can choose a variety of field types, such as file, assets, calendar, dates, text area, text input, etc... 

**Field Name** <br>
These are the appropriate name that the channel tag *{exp:channel}* will use to get information from the respective channel entry. 

    {exp:channel:entries channel="banner" limit="10"}
        {body}
    {/exp:channel:entries}

The {body} tag will coincide with the *body* field within the "banner" channel.

**NOTE**: The {title} field is automatically a channel field, no need to include that. 

<br>

#Channel Categories

> EE CP > Admin > Channel Administration > Channel Categories

These are the categories assigned to the channel and they work in a variety of ways. 

The most common way is to separate various channel entries, but also through the method of adding and pulling information to specific pages. 

Also, Channel Categories are used frequently alongside the [Seg2Cat](http://gotolow.com/addons/low-seg2cat) plugin. Which essentially looks at the URL segments and figures out what categories the name is assigned to. This is useful if you want to have reusable and maintainable templates.


#Docs
- [EE Docs](https://ellislab.com/expressionengine/user-guide/)
- [Calendar Plugin](http://www.solspace.com/docs/calendar/)
- [Stash Docs](https://github.com/HawkRidgeSystems/HRS-Main/wiki/Stash)
- [HRS Logging](http://www.hawkridgesys.com/system)






