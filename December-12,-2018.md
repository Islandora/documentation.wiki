## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Standard Time US (UTC-5)
* Zoom link: https://zoom.us/j/203396828
* IRC:
  * Join the #islandora chat room via [Freenode Web IRC](http://webchat.freenode.net/) (enter a unique nick)
  * Or point your IRC client to #islandora on irc.freenode.net

## Attendees
- Danny Lamb
- Melissa Anez :stars:
- Cricket Deane
- Don Richards
- Jared Whiklo
- Jonathan Green
- Long string of Rosie characters
- Paul Pound
- Seth Shaw

## Agenda

1. CLAW topics for [Islandoracon Workshops](https://docs.google.com/document/d/1FgGH0VVJ2FaensG470fy8mxga8K6DVKJCEkC6vRR9cU/edit#)
1. Making derivative media types configurable: https://github.com/Islandora-CLAW/CLAW/issues/986
1. Altering `rdf:type` using Context ([issue 889](https://github.com/Islandora-CLAW/CLAW/issues/889)): https://github.com/Islandora-CLAW/islandora/pull/107
1. Lots of great improvements, with some notable changes worth discussing: https://github.com/Islandora-Devops/migrate_7x_claw/pull/10
    1. Using "Original File" instead of "Preservation Master File" by default to trigger derivatives
    1. Added `field_pid` to hold the 7.x pid and disambiguate from other identifiers
1. Documentation on migrating with CSVs is complete, needs :eyes: https://github.com/dannylamb/migrate_islandora_csv 
1. ... (feel free to add agenda items)

## Minutes

1. Looking for Islandora CLAW workshop ideas for Islandoracon 2019. They'll go into a survey for community votes in the new year.

2. **Making derivative media types configurable.** PR is going, but it needs some coding standard fixes. Nat has tested. This fixes where derivative creation assumes that the thing you're feeding it is the thing it should be (image-> image, etc). This lets you configuration, so video -> image is possible. Also, Crayfish needs to be updated to point to the newer Chullo.

3. **Altering `rdf:type` using Context**. Configure how you alter rdf based on a configurable field. Any field that provides a list of predicates. Just text - not a list of uris. Needs testing. Other great stuff is coming down the pipe for handling RDF, getting us to nearly where we need to be.

4. A bunch of improvement for 7.x-> CLAW migration. It pulls what it can from Solr (faster!). It can and does parse FOXML when it must. makes taxonomy terms from all your subjects, corporate bodies, etc. Also pulls over all audit datastreams. There are 2 config-altering PRs linked to the issue that are needed for the new stuff to work. Also some changes to handle PIDs so we can disambiguate between "identifier" and the things it can mean. Now there's a PID field. Danny is checking in to see if this direction sounds ok or if he should change course before making more changes. Also changing _Preservation Master_ to _Original File_. Testing instructions: https://github.com/Islandora-Devops/migrate_7x_claw/pull/10#issuecomment-445911296. 

5. **Documentation on migrating with CSVs is complete.** Needs a read by target audience and by experts. It's long and very detailed, but should be enough information to get most typical users into CLAW.

Other topics: Jared has a [Syn PR](https://github.com/Islandora-CLAW/Syn/pull/14) and noticed that we have issues with Syn's JW standard claims, so it's looking for the wrong things. Jared has added this to his PR, but can pull them out to their own PR if folks want.  