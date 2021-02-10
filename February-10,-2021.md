## Time/Place

This meeting is held virtually via Zoom, with an open channel for chatter on Slack. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Standard Time US (UTC-5)
* Zoom link: https://zoom.us/j/97345581392
* Join us on the Slack Islandora 8 Channel https://islandora.slack.com/archives/CM5PPAV28

## Attendees
* Danny Lamb
* Melissa Anez
* Jordan Dukart
* Kristina Spurgin
* Willow Gillingham
* Mark Jordan :star: :muscle:
* Eli Zoller
* Alexander O'Neill
* Seth Shaw
* Alan Stanley
* Don Richards
* Natkeeran Kanthan
* Chris Kellen
* Cary Gordon


## Agenda

1. Next Open Meeting: Feb 23rd
1. My no-gemini PRs are ready:
    1. https://github.com/Islandora/islandora/pull/822
    1. https://github.com/Islandora/Crayfish/pull/111
    1. https://github.com/Islandora/Crayfish-Commons/pull/45
1. Advanced Search just dropped into our collective lap: https://github.com/Islandora/islandora/pull/824
1. Issue Roundup
    1. https://github.com/Islandora/documentation/issues/1749
    1. EDTF Meta Issue: https://github.com/Islandora/documentation/issues/1748
        1. https://github.com/Islandora/documentation/issues/1750
        1. https://github.com/Islandora/documentation/issues/1751
        1. https://github.com/Islandora/documentation/issues/1752
        1. https://github.com/Islandora/documentation/issues/1753
        1. https://github.com/Islandora/documentation/issues/1754
        1. https://github.com/Islandora/documentation/issues/1755
        1. https://github.com/Islandora/documentation/issues/1756
        1. https://github.com/Islandora/documentation/issues/1757
    1. https://github.com/Islandora/documentation/issues/1758
    1. https://github.com/Islandora/documentation/issues/1759
    1. https://github.com/Islandora/documentation/issues/1760
1. PR Roundup:
    1. https://github.com/Islandora/migrate_islandora_csv/pull/40
1. _Feel free to add agenda items..._

(Last 10 Minutes): Roundtable

## Notes

1. Next Open Meeting: Feb 23rd
   Seth might present on [Permissions by Term](https://www.drupal.org/project/permissions_by_term) scalability issues and the alternatives he reviewed; Rosie might demo the [Group](https://www.drupal.org/project/group) module.
1. My no-gemini PRs are ready:
    1. https://github.com/Islandora/islandora/pull/822
    1. https://github.com/Islandora/Crayfish/pull/111
    1. https://github.com/Islandora/Crayfish-Commons/pull/45
    1. PRs are ready to be merged (i.e. they work on an existing box), but there is a problem with pulling down images from Dockerhub. Danny is investigating. Once these are worked out, all we need to do is not deploy Gemini any more. One less microservice!
1. Advanced Search just dropped into our collective lap: https://github.com/Islandora/islandora/pull/824
    OMG @nigelgbanks! Everyone, let's start testing this awesome contribution! Eli pointed out that we need to test with a variety of themes. Some discussion of whether this should be configured as a submodule to Islandora Defaults or just as an independent module.
1. Issue Roundup
    1. https://github.com/Islandora/documentation/issues/1749
       Danny will reset the sandbox to see if it recovers.
    1. EDTF Meta Issue: https://github.com/Islandora/documentation/issues/1748
        1. https://github.com/Islandora/documentation/issues/1750
        1. https://github.com/Islandora/documentation/issues/1751
        1. https://github.com/Islandora/documentation/issues/1752
        1. https://github.com/Islandora/documentation/issues/1753
        1. https://github.com/Islandora/documentation/issues/1754
        1. https://github.com/Islandora/documentation/issues/1755
        1. https://github.com/Islandora/documentation/issues/1756
        1. https://github.com/Islandora/documentation/issues/1757
        1. Thanks @kspurgin for the thorough testing and documenting issues. @seth-shaw-unlv is responding in-issue. He suggests more automated tests for EDTF date functionality.        
    1. https://github.com/Islandora/documentation/issues/1758
       Danny suspects that's typo that gets propagated but still works.
    1. https://github.com/Islandora/documentation/issues/1759
       Danny will investigate - it's probably an easy fix once we track down the exact conditions that fires the warning. If people are seeing this warning they are encouraged to post some details of their Drupal and PHP versions.
    1. https://github.com/Islandora/documentation/issues/1760
       Danny will respond.
1. PR Roundup:
    1. https://github.com/Islandora/migrate_islandora_csv/pull/40
       Danny will ask Bill and Bethany to test.
1. Round table
    1. Kristina: see ETDF items above!
    1. Willow and Eli has been working importing/exporting MODS XML. Likely tuned to local requirements but would like to hear from people who are interested. This work will be on the ASU github so interested community members can check it out.
    1. Mark working a lot on Workbench but is taking a little break to revisit [Islandora Whole Object](https://github.com/mjordan/islandora_whole_object).