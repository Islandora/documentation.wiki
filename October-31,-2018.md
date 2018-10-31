## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Daylight Time US (UTC-4)
* Zoom link: https://zoom.us/j/203396828
* IRC:
  * Join the #islandora chat room via [Freenode Web IRC](http://webchat.freenode.net/) (enter a unique nick)
  * Or point your IRC client to #islandora on irc.freenode.net

## Attendees
- Daniel Lamb
- Melissa Anez
- Jared Whiklo
- Marcus Barnes
- Mark Jordan
- Minnie Rangel
- Natkeeran
- Paul Clifford :jack_o_lantern:
- Paul Pound
- Seth Shaw

## Agenda

1. :jack_o_lantern::jack_o_lantern::jack_o_lantern::jack_o_lantern::jack_o_lantern::jack_o_lantern:
1. CLAW Updates
   - [Islandora-CLAW/controlled_access_terms/pull/13](https://github.com/Islandora-CLAW/controlled_access_terms/pull/13)
1. Should I run OS updates (on a Ubuntu server)? How to test for breaking changes? 
1. Demo: Preservation Reports (https://github.com/mjordan/preservation_reports)
   * Related to https://github.com/Islandora-CLAW/CLAW/issues/927.
1. TIFF has "Unable to Open" error in OpenSeadragon area; bug, config, or?
1. What to show off at iCampCA? Especially basic stuff for Admin track...
1. Demo: https://github.com/Islandora-Devops/migrate_7x_claw/pull/10
1. ... (feel free to add agenda items)

## Minutes

### CLAW Updates
Islandora-CLAW/controlled_access_terms/pull/13
- consolidate search into single term
- mostly getting rid of extraneous config
- PR needs to be tested and merged
- Danny needs to test with link headers code and authorities

### Should I run OS updates (on a Ubuntu server)? How to test for breaking changes?
- No right or wrong
- Danny would run them and test
- Danny hasn't experience breaking changes
- Look for changes to derivative generation tools
- Always want latest Apache, Tomcat, etc. 
- It may be considering how much CLAW should control the OS updates

### Demo: Preservation Reports (https://github.com/mjordan/preservation_reports)
- Related to https://github.com/Islandora-CLAW/CLAW/issues/927
- ChartJS can make nice charts of what's in the repo
- Mark Jordan demoed some of these
- SOLR seems like a good source of information to run the Chart queries against
- Q: Since SOLR is an optional part of the stack, we should maybe consider using a different piece to query
- Feature request: show items added per year
- Feature request: be able to download the data (as .csv)
- Can find the code on Mark's github for testing

### TIFF has "Unable to Open" error in OpenSeadragon area; bug, config, or?
- probably Cantalope having a problem with the TIFF
- We should use JP2s? 
- CLAW tried to use free tools
- Sometimes going to IIIF endpoint is a way to go
- confirm that you can do it directly in Cantalope is a way to try
- connection refused probably means that service is not running 

### What to show off at iCampCA? Especially basic stuff for Admin track...
- Melissa wants to make sure what to cover at the camp
- Danny: the forms and the fields have expanded a lot
- Try to cover more Drupal specific and less Islandora specific
- Demo module is providing all the new fields
- Matomo could be demoed, but it needs data
- Should be added to CLAW playbook README
- Can show what DSIDs map to, vocabulary...
- NOTE: we should be using lobster pictures whenever possible

### Demo: https://github.com/Islandora-Devops/migrate_7x_claw/pull/10 
- Danny demoed 
- Photos from [Pexels](https://www.pexels.com/)
- It runs faster than before because of SOLR
- It worked! (from the command line only)
- some documentation is coming to show people how to do batch uploads