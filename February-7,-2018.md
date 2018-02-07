## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Daylight Time US (UTC-4)
* Dial-in Number: (641) 715-3570
  * Participant Code: 304589#
  * International numbers: [[Conference Call Information]]
  * Web Access: https://www.freeconferencecallhd.com/wp-content/themes/responsive/flashphone/flash-phone.php
* IRC:
  * Join the #islandora chat room via [Freenode Web IRC](http://webchat.freenode.net/) (enter a unique nick)
  * Or point your IRC client to #islandora on irc.freenode.net

## Attendees
- Mark Jordan
- Danny Lamb
- Jared Whiklo 🔥 
- Seth Shaw
- Jon Green
- Natkeeran Kanthan
- Rosie Lefaive

## Agenda

1. [SUPER COOL ANSIBLE TESTING](https://github.com/Islandora-CLAW/CLAW/issues/794)
1. https://github.com/Islandora-CLAW/CLAW/issues/793
1. [Neat usage stats use case](https://github.com/Islandora-CLAW/CLAW/issues/792)
1. https://github.com/Islandora-CLAW/CLAW/issues/795
1. ..feel free to add you own agenda items

## Minutes
1. Could be a lot of copy-paste to spread this to the other repositories. Largest issue is getting the dependencies into the roles to allow them to install properly. If anyone wants to help out. 

     Also could we run this against the whole playbook, but it will require a slightly different technique to do it.

     Setting blazegraph JAVA_OPTs by templating the web.xml??

     Seth was editing the set-env.sh script.

     When testing there are no group_vars so it has to be defined in the role. 

     No luck getting ansible to set environment variables, so using this set-env.sh

     Either agree on a way to set JAVA_OPTS. Gets ugly when you are trying to insert based on a regex.

     Using a variable in the group_vars to store all these JAVA_OPTS.

     Need to add documentation so people coming to it, can use this.

1. Use webserver_app_user instead of drupal_public_filesystem_user. Consensus is to move forward with this.

1. Make sure we provide the data that is required for the [Piwik module](https://www.drupal.org/project/piwik)

   This is better than the current method because

    1. Doesn't use Drupal database tables.
    1. Not affected by front end caching.
    1. Highly customizable
    1. Can be hosted on a separate server from your repository.
    1. Can be run on a locally managed server, handle your own privacy.

    IR interest group is interested in tracking data for items pages, but also to convey value to faculty heads and authors. Coming up with a Islandora default set of variable/data and some default reports would make it easier to sell people on it. If the IR interest group comes out with a set of common needs that would be helpful.

     Customizable reports for your clients to.

1. New condition to allow a context tied to a particular datastream with knowledge of who owns it and what field it uses to reference it. Needs someone to test it.

