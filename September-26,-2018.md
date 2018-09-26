## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Daylight Time US (UTC-4)
* Zoom link: https://zoom.us/j/203396828
* IRC:
  * Join the #islandora chat room via [Freenode Web IRC](http://webchat.freenode.net/) (enter a unique nick)
  * Or point your IRC client to #islandora on irc.freenode.net

## Attendees

- Daniel Lamb
- Melisssa Anez
- Alan Stanley
- Bethany Seeger
- Jonathan Green :stars:
- Natkeeran
- Paul Pound
- Seth Shaw
- Yamil Suarez

## Agenda

1. [Technical Roadmap Announced](https://islandora.ca/content/open-revew-technical-roadmap)
1. [Broken Block Placement](https://github.com/Islandora-CLAW/CLAW/issues/931)
    1. [PR to fix](https://github.com/Islandora-CLAW/islandora/pull/99) blocked by...
    1. [PR to fix Travis](https://github.com/Islandora-CLAW/CLAW/pull/944)
1. [Running ffmpeg using CmdExecuteService](https://github.com/Islandora-CLAW/CLAW/issues/943)
    1. This could get us audio and video derivatives
1. [Matomo (formerly Piwik)](https://github.com/Islandora-CLAW/CLAW/issues/792)
1. ... (feel free to add agenda items)

## Minutes

### Items from Agenda

1.    * Danny wrote a blog post on Islandora.ca
      * There is a google doc and the CLAW issue queue
      * Thats where to go to give feedback or input on issues
      * Open for community review
      * The idea is that this is priority order 
      * Feedback will be compiled into a final draft, which will eventually be presented to the board
      * *PLEASE* give feedback! More feedback the better
1.    * [PR to fix](https://github.com/Islandora-CLAW/islandora/pull/99)
      * We broke core block placement in 8.6 
      * Nat found the issues
      * Our conditions are getting added to other blocks
      * No way to deal with that right now, [core drupal ticket](https://www.drupal.org/node/2284687)
      * Out fix is to form alter the conditions out of the form
      * This uncovered that we broke travis 🤮
          * fix out there for this as well
          * just needs someone to merge
1.    * [Running ffmpeg using CmdExecuteService](https://github.com/Islandora-CLAW/CLAW/issues/943) 🙌🏻
      * Command is hanging
      * Might be a issue with pipes
      * Patch that demonstrates the possible issue here: https://www.drupal.org/files/issues/deadlock-2842555-12.patch
1.    * [Matomo (formerly Piwik)](https://github.com/Islandora-CLAW/CLAW/issues/792)
      * Nat made a ansible role for matomo
      * PR that will install server in playbook
      * PR also installs module 
      * Super exciting work to get statistics working in CLAW 👏🏻
1.    * Danny is working on [#888](https://github.com/Islandora-CLAW/CLAW/issues/888) 
      * Having some issues with the rebase

### Additional chat
 
* Paul: Are taxonomy terms versionable? 
  * https://www.drupal.org/project/drupal/issues/2880149
  * It looks like they are not currently
  * Paul isn't sure if its a big deal or not
  * Something we might want to refer to metadata folks
  * If we are happy with taxonomy terms for everything else, then maybe we can pull versioning from Drupal
  * Its possible we could work on contributing versioning back to Drupal as well

* Is anyone paying attention to [OCFL](https://ocfl.io)?
  * Might be something that we want to consider for Islandora
  * Filenames are important with OCFL, so its something we need to pay attention to
  * Might be a possibility that we can leverage it though fedora
  * Its possible that we should create a roadmap issue for this

