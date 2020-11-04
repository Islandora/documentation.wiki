## Time/Place

This meeting is held virtually via Zoom, with an open channel for chatter on Slack. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Standard Time US (UTC-5)
* Zoom link: https://zoom.us/j/97345581392
* Join us on the Slack Islandora 8 Channel https://islandora.slack.com/archives/CM5PPAV28

## Attendees
* Danny Lamb
* Melissa Anez
* Willow Gillingham
* Alan Stanley
* Jordan Dukart
* Seth Shaw
* Alexander O'Neill :star: :muscle: 
* Adam Vessey
* Eli Zoller
* Nguyen Huynh
* Hertzel Armengol

## Agenda

1. How are you doing?
1. Merging two different "islandora_tokens" modules with J Hunt and ASU's (Willow) 
1. ISLE Sprint Underway
    1. https://github.com/orgs/Islandora/projects/2
1. Issue Roundup
    1. https://github.com/Islandora/documentation/issues/1675
    1. https://github.com/Islandora/documentation/issues/1660
    1. cantaloupe behind SSL
    1. https://github.com/Islandora/documentation/issues/1677
    1. https://github.com/Islandora/documentation/issues/1678
1. PR Roundup
    1. https://github.com/Islandora-Devops/islandora-playbook/pull/193
1. _Feel free to add agenda items..._

### Notes

## Islandora tokens 

Existing module: https://github.com/kayakr/islandora_tokens 

Linked agent token: ASU: https://github.com/asulibraries/islandora-repo/tree/develop/web/modules/custom/islandora_t

Failed on Travis and hasn't been looked at in a while.

Seth will re-trigger build.

Patch for custom delimiter in Schema Metatag: https://www.drupal.org/project/metatag/issues/3067803

Jonathan Hunt's token modules are to do with finding derivatives.

There are issues with Jonathan Hunt's PR so Willow will incorporate changes.

### ISLE Sprint

Tickets assigned already. 

Dedicated GitHub project, integrated with Github Actions.

Danny working on making Gemini URLs portable.


### Issue Roundup

1. https://github.com/Islandora/documentation/issues/1675

Fedora URIs require a cache clear when node first created.

Alan to look at it.

2. https://github.com/Islandora/documentation/issues/1660

Agreement that this is an issue that should be solved.

A form alter hook can be used for this.

This will lead to more formalization of the content modelling.

1. cantaloupe behind SSL

Canteloupe 3.3 behind SSL with an HTTPS base URI, it's not passing the right headers. Known issue with Canteloupe.

Fix is to update to Canteloupe 4.1.

Also an issue with ISLE

Seth says: We are running cantaloupe 4.1.6; although we haven’t done SSL yet. 

1. https://github.com/Islandora/documentation/issues/1677

Updates to style guide as per DIG meeting.

Propsoal to add last edit date to pages.

1. https://github.com/Islandora/documentation/issues/1678

