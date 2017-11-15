## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 1:00AM Eastern Standard Time US (UTC-5)
* Dial-in Number: (641) 715-3570
  * Participant Code: 304589#
  * International numbers: [[Conference Call Information]]
  * Web Access: https://www.freeconferencecallhd.com/wp-content/themes/responsive/flashphone/flash-phone.php
* IRC:
  * Join the #islandora chat room via [Freenode Web IRC](http://webchat.freenode.net/) (enter a unique nick)
  * Or point your IRC client to #islandora on irc.freenode.net

## Attendees
* Jared Whiklo
* Melissa Anez ⭐️ 
* Marcus Barnes
* Seth Shaw
* Jonathan Roby
* Natkeeran
* Yamil Suarez


## Agenda
1. Install Sprint 2 Ongoing: https://github.com/orgs/Islandora-CLAW/projects/2
1. https://github.com/Islandora-CLAW/CLAW/issues/741
1. https://github.com/Islandora-CLAW/CLAW/issues/748
1. https://github.com/Islandora-CLAW/CLAW/issues/754
    1. If everyone agrees to using PHP 7, then removing 5.6 support is on the table.
1. https://github.com/Islandora-CLAW/CLAW/issues/755
1. ... (feel free to add agenda items)

## Minutes

* Install Sprint 2 Ongoing: https://github.com/orgs/Islandora-CLAW/projects/2
    * Five tickets already completed. Another has been tested and is done but Jared is waiting to merge. Two more Ready to Test.
* https://github.com/Islandora-CLAW/CLAW/issues/741
   * Preparing for Drupal 8.4. Media has been brought into core and we'll need to adjust to fit. Might fix an issue where Islandora does not uninstall. Placeholder ticket to document that this is coming. Good place to note any other 8.4 changes that we should be aware of.
* https://github.com/Islandora-CLAW/CLAW/issues/748
   * Jonathan is trying to standup vagrant on Windows and had a big crash. Fixed by downgrading to vagrant version 1.8.5. Error was with vagrant 1.1.9
* https://github.com/Islandora-CLAW/CLAW/issues/754 - Drupal 8 need php 5.5.9+ - CentOS installed 5.4.6
    * If everyone agrees to using PHP 7, then removing 5.6 support is on the table.
    * PHP 7 may not be doable for everyone (SI has issues with it, for instance)
    * Maybe we leave this to the institution, as a requirement to fulfil how they prefer.
* https://github.com/Islandora-CLAW/CLAW/issues/755
    * Some simple, but very doable, changes to increase security for the CLAW playbook
    * Break them out into separate tickets, so they're easier for people to tackle. Nat will do this.

**Closing notes:**

* Jared asks for more people to try out https://github.com/Islandora-CLAW/CLAW/issues/640 and test. Important changes to go in after the sprint. 