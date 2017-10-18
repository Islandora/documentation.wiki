## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 9:00AM Eastern Daylight Time US (UTC-4)
* Dial-in Number: (641) 715-3570
  * Participant Code: 304589#
  * International numbers: [[Conference Call Information]]
  * Web Access: https://www.freeconferencecallhd.com/wp-content/themes/responsive/flashphone/flash-phone.php
* IRC:
  * Join the #islandora chat room via [Freenode Web IRC](http://webchat.freenode.net/) (enter a unique nick)
  * Or point your IRC client to #islandora on irc.freenode.net

## Attendees
- Daniel Lamb
- Jonathan Green
- Yamil Suarez
- Natkeeran Kanthan

## Agenda

1. [Upcoming Sprint Signup](https://docs.google.com/spreadsheets/d/1s5GCs9zrJsXevOulyRehpC-wdn4ShOVvEeaHDN_A2eo/edit#gid=130055771)
1. JWT authentication and using [existing/registered claims](https://tools.ietf.org/html/rfc7519#section-4.1) and/or the [webid](https://github.com/solid/webid-oidc-spec) claim rather than purely [custom claims](https://git.io/vdP9M) (acoburn).
2. ... (feel free to add agenda items)

## Minutes
- Using registered claims seems like a good idea but it will require some investigations to see if both the PHP and Java JWT libraries we're using support them. 
- Clarification on CLAW: We will be targeting Fedoara 5, which means existing users will go from Drupal 7 and Fedora 3 to Drupal 8 and Fedora 5.  For programmers it would be a bigger deal because of changes in interaction models, but to end users, the difference between 4 and 5 is pretty small.