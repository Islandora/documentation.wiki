## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Daylight Time US (UTC-4)
* Zoom link: https://zoom.us/j/203396828
* IRC:
  * Join the #islandora chat room via [Freenode Web IRC](http://webchat.freenode.net/) (enter a unique nick)
  * Or point your IRC client to #islandora on irc.freenode.net

## Attendees
- Daniel Lamb
- Bethany Seeger
- Jonathan Green
- Marcus Barnes
- Minnie Rangel
- Natkeeran
- Paul Clifford
- Seth Shaw
- Yamil Suarez

## Agenda

1. iCamp CA is happening
*   No Melissa so no recording (so shaky notes)
*   adding more claw into the material at the iCamps, devoting 1/2 day in the Admin Track

2. https://github.com/Islandora-CLAW/CLAW/issues/968
*   Ticket submitted, Seth Shaw added a PR which Danny Merged so testing
	* the issue was a bug with #888
3. Video Derivatives:
    * work going on here: 4 PRs going on right now 
    * Pulling islandora image module to ship with it

    Jared:
    1. https://github.com/Islandora-CLAW/islandora_demo/pull/6
    1. https://github.com/Islandora-CLAW/islandora/pull/103

    Matt provided PRS for Crayfish & Crayfish-commons
    1. https://github.com/Islandora-CLAW/Crayfish/pull/52
    1. https://github.com/Islandora-CLAW/Crayfish-Commons/pull/20

    Danny started on:
    1. Starting on https://github.com/Islandora-CLAW/CLAW/issues/957
       * go through in alpaca and separate the xml out of each of the modules and make them separate so that we can reuse the houdini connector to create derivative generation for video & ocr
       * we will have 1 piece of JAVA code that you deploy for each configuration

1. Batch Export: https://github.com/dannylamb/migrate_7x_claw/tree/batch-import
    1. https://github.com/dannylamb/migrate_7x_claw/blob/batch-import/src/Plugin/migrate/source/Directory.php
    1. https://github.com/dannylamb/migrate_7x_claw/blob/batch-import/src/Plugin/migrate_plus/data_parser/PathInfo.php
1. Rename islandora_demo to islandora_ext?
1. ... (feel free to add agenda items)

## Minutes