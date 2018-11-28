## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Standard Time US (UTC-5)
* Zoom link: https://zoom.us/j/203396828
* IRC:
  * Join the #islandora chat room via [Freenode Web IRC](http://webchat.freenode.net/) (enter a unique nick)
  * Or point your IRC client to #islandora on irc.freenode.net

## Attendees
- Daniel Lamb
- Melissa Anez
- Aaron Birkland
- Don Richards
- Jared Whiklo
- Jonathan Green
- Marcus Barnes
- Mark Jordan
- Minnie Rangel
- Natkeeran
- Paul Pound
- Rosie LeFaive :stars:
- Seth Shaw
- Yamil Suarez
- Bethany Seeger

## Agenda

1. Welcome new committer: Rosie LeFaive :champagne: 
  * also, UPEI will be doing some RDM work funded by CANARIE: https://www.canarie.ca/rdm-funding-call-recipients/
1. https://github.com/Islandora-CLAW/CLAW/issues/966
  * It was caused by a bug in Fedora 5's RC. It is filtering out all roles that aren't FedoraUser or FedoraAdmin; it caused Shiro on the Fedora side to be unhappy. So we're reverting our valve (Danny has a PR)... which means we'll have to update Syn and create a new (reverted) version.
  * There's a PR open in Fedora 5 and Jared suggests we test with that (and reverted Syn) to see if that allows us to "put stuff in fedora" or if we have to also change Syn (to pass FedoraUser instead of Islandora). It should be fixed soon, so we'll wait on that.  
  * we should start shipping with a default WebAC policy at the root object, but we'll wait for this before starting work on that.


    1. https://github.com/Islandora-CLAW/Syn/pull/13
1. CSV Migration Example / Documentation: https://github.com/dannylamb/migrate_islandora_csv
1. https://github.com/mjordan/islandora_riprap demo (related to https://github.com/Islandora-CLAW/CLAW/issues/927)
1. ... (feel free to add agenda items)

## Minutes