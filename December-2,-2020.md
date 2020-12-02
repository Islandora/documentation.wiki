## Time/Place

This meeting is held virtually via Zoom, with an open channel for chatter on Slack. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Standard Time US (UTC-5)
* Zoom link: https://zoom.us/j/97345581392
* Join us on the Slack Islandora 8 Channel https://islandora.slack.com/archives/CM5PPAV28

## Attendees
* Daniel Lamb
* Melissa Anez
* Daniel Aitken
* Alan Stanley
* Eli Zoller
* Kristina Spurgin
* Gavin Morris
* Jordan Dukart
* Alexander O'Neill
* Mark Jordan :star: :muscle: 
* Seth Shaw
* Nat Kanthan
* Rosie Le Faive
* Willow Gillingham
* Jared Whiklo
* Jonathan Green
* Cary Gordon

## Agenda

1. New Committers!
1. Another [open meeting](https://docs.google.com/document/d/17edM93vSwFfooehVhwB3IB14S8GuwjUjYn9h_FNhjiQ/edit?usp=sharing) coming up. Any demos?
1. [Drupal 9 sprint](https://islandora.ca/content/upcoming-sprint-drupal-9-compatibility). [Sign up](https://docs.google.com/spreadsheets/d/1s5GCs9zrJsXevOulyRehpC-wdn4ShOVvEeaHDN_A2eo/edit#gid=2024612144) to join in.
1. Travis update
1. Issue Roundup
    1. https://github.com/Islandora/documentation/issues/1718 
1. Open PRs
    1. https://github.com/Islandora/islandora/pull/809
    1. https://github.com/Islandora/islandora/pull/808
    1. https://github.com/Islandora/Crayfish/pull/109
    1. https://github.com/Islandora/controlled_access_terms/pull/61
    1. https://github.com/Islandora/controlled_access_terms/pull/60
    1. https://github.com/Islandora/islandora/pull/812
    1. https://github.com/Islandora/islandora_defaults/pull/33
    1.
1. _Feel free to add agenda items..._

## Notes

1. New Committers!
   * Dan Aitken and Gavin Morris. FTW!
1. Another [open meeting](https://docs.google.com/document/d/17edM93vSwFfooehVhwB3IB14S8GuwjUjYn9h_FNhjiQ/edit?usp=sharing) coming up. Any demos?
   * Mark will demo Islandora Workbench
   * Open mic - all demos welcome
1. [Drupal 9 sprint](https://islandora.ca/content/upcoming-sprint-drupal-9-compatibility). [Sign up](https://docs.google.com/spreadsheets/d/1s5GCs9zrJsXevOulyRehpC-wdn4ShOVvEeaHDN_A2eo/edit#gid=2024612144) to join in.
   * Starts next week, already got some signups
   * Each of the Islandora modules needs to be audited, and split out any work that needs to be done. @elizoller says running tests without the supress-deprecations flag and says doing so flags some unexpected errors that probably aren't related to Islandora code. Danny advises not including that flag.
   * Alexander asked if we need to test upgrading a site to the D9-ready code. Danny thinks that using composer to update from 8.x to 9.x should be a first test.
   * Jordan reminded group that "upgrading to D9" will also involve updating a bunch of non-Islandora contrib modules. Making sure that these updated modules all still work as expected on an Islandora site will be something to watch.
   * Danny: once the Islandora modules are D9-ready, we should tag them as a release. Maybe early in the new year?
   * Post Isladnora 8, Islandora will be called.... Islandora 9.
1. Travis update
   * Danny is negotiating with Travis to let us continue to use travis-ci gratis. He thinks that that the queuing we're seeing is probably not going to be eliminated by that however. If this become a major issue, we can consider moving to GitHub Actions. Gavin asked if we should consider moving sooner rather than later. Let's wait to see what comes of Danny's negotiation with Travis.
1. Issue Roundup
    1. https://github.com/Islandora/documentation/issues/1718
       * Could be related to the theme we use for our docs? Eli tested and thinks that's the case. PRs to address are welcome.
1. Open PRs
    1. https://github.com/Islandora/islandora/pull/809
       * Would be great to get this merged before the sprint. Can be tested on just Drupal 8 and 9 (no need to test in a full Islandora environment yet).
    1. https://github.com/Islandora/islandora/pull/808
       * Mark will smoke test and review.
    1. https://github.com/Islandora/Crayfish/pull/109
       * Merged!
       * Gavin says that ISLE committers should be aware of this and test it.
    1. https://github.com/Islandora/controlled_access_terms/pull/61
       * Merged!
    1. https://github.com/Islandora/controlled_access_terms/pull/60
       * Merged, as discussed in call.
    1. https://github.com/Islandora/islandora/pull/812
       * Some discussion during call, some glitches in testing. Eli will follow up with Seth. Adam asked if the name of the configuration should be "islandora_breadcrumb_settings" or something similar.
    1. https://github.com/Islandora/islandora_defaults/pull/33
       * Anyone can merge now.
1. Hertzel brought up a couple of potential issues that might need PRs to fix. He'll create PRs.
1. Alexander bumped a PR on the Playbook (PR 95) that should be merged.
1. Hertzel asked about the status of Composer 2. 