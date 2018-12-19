## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Standard Time US (UTC-5)
* Zoom link: https://zoom.us/j/203396828
* IRC:
  * Join the #islandora chat room via [Freenode Web IRC](http://webchat.freenode.net/) (enter a unique nick)
  * Or point your IRC client to #islandora on irc.freenode.net

## Attendees

* Danny Lamb
* Melissa Anez 🤶 
* Alan Stanley
* Seth Shaw
* Eli Zoller
* Natkeeran
* Mark Jordan


## Agenda

1. New Years Resolutions
    1. Testing/Documentation Sprint
    1. Formalized Committer's Workflow
    1. Release!
 
1. ~https://github.com/Islandora-CLAW/CLAW/issues/966~ We now ship with Fedora 5! :champagne: :champagne: :champagne: 
1. Someone Please Test https://github.com/Islandora-Devops/migrate_7x_claw/pull/10 :sob:
1. Gonna bring this into the Foundation's github org: https://github.com/dannylamb/migrate_islandora_csv
1. https://github.com/Islandora-CLAW/jsonld/pull/31
1. https://github.com/Islandora-CLAW/islandora/pull/107
1. Easy one to test: https://github.com/Islandora-CLAW/CLAW/issues/990
1. Easy one to do: https://github.com/Islandora-CLAW/CLAW/issues/991
1. ... (feel free to add agenda items)

## Minutes

1. New Year's Resolutions - goals for early 2019. Documentation needs some love, so a targeted sprint would be good. It's also time to formalize our workflow. We've been kind of using the 7.x workflow, but we should write something down. There are new things in GitHub that make things different, which we should account for. And we should release!

2. Fedora 5 now works! Thanks whikloj for liaising with Fedora to get us there. This is seamless to the end user, but is a big milestone for the back end as we can now program against it. New features are coming.

3. https://github.com/Islandora-Devops/migrate_7x_claw/pull/10 needs testing by some one other than dhlamb and mjordan because they have both touched the commit. This is *most* of what you need to migrate from 7.x to Islandora CLAW.

4. Danny's super detailed CSV migration docs are coming into our repo docs.

### Issue round up:

1. https://github.com/Islandora-CLAW/jsonld/pull/31 - recently merged
1. https://github.com/Islandora-CLAW/islandora/pull/107 - one half of JSON-LD handling stuff. It should go first because the other one builds on it. 
1. Easy one to test: https://github.com/Islandora-CLAW/CLAW/issues/990 - pull in the features and test. We're missing rdf mappings; this fixes that
1. Easy one to do: https://github.com/Islandora-CLAW/CLAW/issues/991

Next meeting is 2019!