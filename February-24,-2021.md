## Time/Place

This meeting is held virtually via Zoom, with an open channel for chatter on Slack. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Standard Time US (UTC-5)
* Zoom link: https://zoom.us/j/97345581392
* Join us on the Slack Islandora 8 Channel https://islandora.slack.com/archives/CM5PPAV28

## Attendees
* Danny Lamb
* Melissa Anez :star: :muscle:
* Don Richards
* Alan Stanley
* Adam Vessey
* Alexander O'Neill
* Brandon Weigel
* Eli Zoller
* Kristina Spurgin
* Kyle Hunh
* Mark Jordan 
* Willow Gillingham
* Abhishek Kamble
* Rachana Bandapalle
* Bethany Seeger

## Agenda

1. It's Melissa's Last Meeting :cry: :cake: :tada: :cry: 
1. Upcoming MIG Sprint: March 8th - 19th
    1. Sign up sheet: https://docs.google.com/spreadsheets/d/1s5GCs9zrJsXevOulyRehpC-wdn4ShOVvEeaHDN_A2eo/edit#gid=48533286
    1. Task List: https://docs.google.com/spreadsheets/d/1-L_eAaNBvnVWb05HFrnNHKM6Bn2ULDKxurB9ZXRYCpU/edit#gid=0
1. Issue Roundup
    1. https://github.com/Islandora/documentation/issues/1764
    1. https://github.com/Islandora/documentation/issues/1765
    1. https://github.com/Islandora/documentation/issues/1766
1. PR Roundup
    1. https://github.com/Islandora/islandora_defaults/pull/46
    1. https://github.com/Islandora/islandora/pull/824
1. _Feel free to add agenda items..._

(Last 10 Minutes): Roundtable

## Notes

## Notes

1. Yup 👋 

1. The MIG is running a sprint. This is the first time an IG has initiated a sprint all on their own, which is a great model for the community. The goal for this one is to audit/explore/verify metadata mapping and look for gaps. CLAs not needed to sign up for this one. 

1. Issue Roundup:
     1. Islandora link headers grow unbounded - the underlying cause is a feature that no one seems to want, so Danny is leaning toward burning it down. Cud be repackaged as a separate module instead?
     1. migrate_7x_claw updates - Drupal 9 updates. Nothing very significant. Danny will test but would like some others to try it out too. 
     1. Linked agent URIs have format=jsonld query param appended in fedora/triplestore -  This appears to be a real live bug! Kristina will test and verify if this happens in her Islandora too.

1. PRs
     1. Clean up islandora_defaults so it's "clean" after install - pulls out the cruft that hitches alng for a ride with defaults when exporting. There are also issues with submodules not being caught by the export process. Maybe take the submodules out and put them in their own repos? Or throw everything into defaults. All, or nothing? Either way, make it easier for non-tech people to use the UI to export config and make PRs. This is difficult work, but important. Maybe this should be the subject of an upcoming sprint. 
     1. Added islandora_advanced_search module - Alan has tested. Greats module, one small suggestion about where to put config. Does this need to be a submodule as Islandora, or can it stand alone?

1. Roundtable:
    - Danny has been working on deployment. Once you have ISLE, pretty much every major hosting vendor has some kind of one-click launch (Digital Ocean, Azure, AWS, etc) that's compatible. It takes eight lines of code to build and launch a sandbox. 
    - Mark & Don: Don has open a PR on Islandora Workbench to dockerize it 😃 