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
- Daniel Lamb
- Eddie Rubeiz
- Bryan Brown
- Rosie LeFaive
- Natkeeran Kanthan
- Kim Pham
- Jared Whiklo :star2:


## Agenda

1. Install Sprint
    1. https://docs.google.com/spreadsheets/d/1s5GCs9zrJsXevOulyRehpC-wdn4ShOVvEeaHDN_A2eo/edit?usp=sharing
    1. https://doodle.com/poll/gswi34fv8n46c4yy
1. https://github.com/Islandora-CLAW/Crayfish/pull/38
1. https://github.com/dannylamb/islandora_xml_import
1. ... (feel free to add agenda items)

## Minutes

1. Last two weeks of August. 

     Links above for signing up, and for a planning meeting. 

     Have one meeting a week before the sprint getting a plan in place before the actual sprint. Lurkers are welcome to all the meetings. 

     Hoping to have all our claw vagrant stuff into Ansible and use that for vagrant and the sandbox.

1. Pull Request that is not seeming to work out.

     Perhaps it is Danny's instructions, if anyone would like to try that it would be appreciated.

     Danny is going to try with claw vagrant to see if the issues others (Jared and Adam) are experiencing will appear.

1. To break up the monotony Danny wrote the starts of a XML -> field mapper.

     Modelled a list of XPaths to fields as a configuration entity and built a snazzy form you can use to build up as a new configuration entity.

     Still needs an action to occur (upload form, choose mapping, get new object with correctly filled out fields). But it is a start.

     Also this was a refresher on configuration entity in Drupal 8. Also a good refresher on AJAX in Drupal 8.

1. Other issues that could use some eyes.
     - https://github.com/Islandora-CLAW/CLAW/issues/685
     - https://github.com/Islandora-CLAW/jsonld/pull/23

1. Lots of discussion about using Solr in Drupal 8 and CLAW.

     Nat has written [some documentation](https://github.com/Natkeeran/Notes/blob/master/Configuring%20Apache%20Solr%20Search%20and%20Facets%20in%20CLAW.md) which we want to incorporate into [technical documentation](https://github.com/Islandora-CLAW/CLAW/tree/master/docs/technical-documentation).

     Also need to make the URL https://islandora-claw.github.io/CLAW/islandora/README/ easier to find.