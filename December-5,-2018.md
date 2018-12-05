## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Standard Time US (UTC-5)
* Zoom link: https://zoom.us/j/203396828
* IRC:
  * Join the #islandora chat room via [Freenode Web IRC](http://webchat.freenode.net/) (enter a unique nick)
  * Or point your IRC client to #islandora on irc.freenode.net

## Attendees
- Danny Lamb
- Melissa Anez
- Cricket Haygood Deane
- Don Richards
- Jared Whiklo
- Paul Pound
- Seth Shaw
- Rosie "Crazy Letters" LeFaive

## Agenda

1. Issue Roundup
    1. Content translation breaks derivatives: https://github.com/Islandora-CLAW/CLAW/issues/985
    1. Video derivative events fired when creating images: https://github.com/Islandora-CLAW/CLAW/issues/982
    1. Crayfish Authentication Exceptions: https://github.com/Islandora-CLAW/CLAW/issues/981
    1. Migrating AUDIT datastreams: https://github.com/Islandora-CLAW/CLAW/issues/917
        1. PR: https://github.com/Islandora-Devops/migrate_7x_claw/pull/11
    1. Indexing EDTF in Solr: https://github.com/Islandora-CLAW/CLAW/issues/962; there are two apparent options:
        1. Abandon EDTF for standard Datetime or Datetime Range fields (existing widgets force users to pick a certain day).
        2. Adapt EDTF to mimic Datetime Range (but will probably serialize in our JSON-LD as the earliest date instead of the EDTF string unless we pull some of the same stunts planned for https://github.com/Islandora-CLAW/CLAW/issues/889 and  https://github.com/Islandora-CLAW/CLAW/issues/916.)
1. ... (feel free to add agenda items)

## Minutes