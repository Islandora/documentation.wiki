## Time/Place

This meeting is held virtually via Zoom, with an open channel for chatter on Slack. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Standard Time US (UTC-5)
* Zoom link: https://zoom.us/j/97345581392
* Join us on the Slack Islandora 8 Channel https://islandora.slack.com/archives/CM5PPAV28

## Attendees
* Danny Lamb
* Melissa Anez
* Jordan Dukart
* Eli Zoller
* Rosie Le Faive
* Adam Vessey
* Seth Shaw
* Willow Gillingham
* Mark Jordan
* Alexander O'Neill
* Brandon Weigel
* Natkeeran
* Nguyen Huynh
* Hertzel Armengol

## Agenda

1. New committers!
1. ISLE Sprint Update
1. Travis and Composer 2
    1. https://github.com/Islandora/controlled_access_terms/pull/57
    1. https://github.com/Islandora/islandora_defaults/pull/38
    1. https://github.com/Islandora/carapace/pull/23
    1. https://github.com/Islandora/jsonld/pull/48
    1. https://github.com/Islandora/openseadragon/pull/32
1. Issue Roundup
    1. https://github.com/Islandora/documentation/issues/1678
    1. https://github.com/Islandora/documentation/issues/1680
    1. https://github.com/Islandora/documentation/issues/1681
    1. https://github.com/Islandora/documentation/issues/1685
    1. https://github.com/Islandora/documentation/issues/1690
    1. https://github.com/Islandora/documentation/issues/1700
    1. https://github.com/Islandora/documentation/issues/1701
1. PR Roundup
    1. https://github.com/Islandora-Devops/ansible-role-alpaca/pull/9
    1. https://github.com/Islandora/Crayfish/pull/109
    1. https://github.com/Islandora-Devops/isle-buildkit/pull/85
    1. _Feel free to add an PRs you would like to see addressed..._
1. _Feel free to add agenda items..._



## Notes
1. New Committers  - Welcome Bethany!
2. ISLE Sprint Update - concluded, a few remaining things wrapping up now. Outcome is good - got most of what we wanted. The main thing is that you can move things from one domain to another via ISLE. Example - have one server for ingestion and one for production and easily move content (ie fedora, solr) from one to another. A lot of updates with regards to the domain. One interesting takeaway - we may not need Gemini at all. This unlocks Danny from being able to move the Future.islandora.ca site from a non-ISLE to an ISLE-based site. This will need some serious documentation effort.
3. Travis and Composer 2 - Danny looking for assistance with these pulls to get Composer updated and Travis happy. No immediate plans to move away from Travis because we aren't beyond their usage allowances right now. Eventually we'll have to consider moving, but for now - its ok.
4. Issue Roundup
    1. https://github.com/Islandora/documentation/issues/1678 - At this point, would require installing a content type and checking a checkbox in a config page. Danny set to look at a module from Alex that includes a new content type. Would be nice to have a UI "wizard" for building custom "Islandora" content types. The wizard could adjust related contexts.
    1. https://github.com/Islandora/documentation/issues/1680 and https://github.com/Islandora/documentation/issues/1681 - Next sprint will be D9 readiness. Doesn't look too bad. Danny wants to schedule this sprint before the end of the year. Most likely an issue with other contrib modules rather than our modules.
    1. https://github.com/Islandora/documentation/issues/1685 - needs a new ticket
    1. https://github.com/Islandora/documentation/issues/1690 - Danny and Nick both have PRs - Danny probably just needs to clean up https://github.com/Islandora-Devops/ansible-role-alpaca/pull/9/files

This is where we got to.


