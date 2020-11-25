## Time/Place

This meeting is held virtually via Zoom, with an open channel for chatter on Slack. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Standard Time US (UTC-5)
* Zoom link: https://zoom.us/j/97345581392
* Join us on the Slack Islandora 8 Channel https://islandora.slack.com/archives/CM5PPAV28

## Attendees
* Danny Lamb
* Melissa Anez
* Alan Stanley
* Jordan Dukart
* Willow Gillingham
* Don Richards
* Jared Whiklo
* Eli Zoller :star: :muscle: 
* Adam Vessey
* Alexander O'Neill
* Nguyen Huynh
* Rosie Le Faive

## Agenda

1. 🦃 
1. _Feel free to add agenda items..._
1. Issue Roundup
    1. https://github.com/Islandora/documentation/issues/1701
    1. https://github.com/Islandora/documentation/issues/1703
    1. https://github.com/Islandora/documentation/issues/1707
    1. https://github.com/Islandora/documentation/issues/1709
    1. https://github.com/Islandora/documentation/issues/1710
    1. https://github.com/Islandora/documentation/issues/1711
    1. https://github.com/Islandora/documentation/issues/1712
    1. https://github.com/Islandora/documentation/issues/1713
    1. https://github.com/Islandora/documentation/issues/1715
1. PRs
    1. https://github.com/Islandora/islandora/pull/809
    1. https://github.com/Islandora/documentation/pull/1672
    1. https://github.com/Islandora/islandora/pull/808
    1. https://github.com/Islandora/islandora/pull/810
    1. https://github.com/Islandora/Crayfish/pull/109


## Notes
1. Issue Roundup
    i. https://github.com/Islandora/documentation/issues/1701 - ubuntu test is failing in travis, will have to be reviewed
    ii. https://github.com/Islandora/documentation/issues/1703 - need to discuss technical implementation of an inline entity form for typed relation
    iii. https://github.com/Islandora/documentation/issues/1707 - needs a flag "enforced" in the module yml to automatically remove the config on the uninstall of the islandora_breadcrumbs module. willow will submit a PR
    iv. https://github.com/Islandora/documentation/issues/1709 - Fedora 6 alpha release! no changes in the API. should be able to slot in but could require different configuration - no more repository.json, now an application properties file. hertzel and noah (born digital) are going to test this in ISLE next week. there is a docker image for the alpha, but we'd need to layer on the JWT stuff. 
    v. https://github.com/Islandora/documentation/issues/1710 - the change to OSD being CDN-hosted instead of locally hosted has been merged but it hard coded the version of OSD. this is a ticket to make that version variable more configurable. bethany suggests just making this config as opposed to messing with the difficult/confusing route of dynamic library variable. so it could be an easy fix.
    vi. https://github.com/Islandora/documentation/issues/1711 - ansible 2.10 not working with playbook. big sur defaults to python 3.9 and ansible 2.8 works with python 3.8. documentation may need updating as well as additional testing of the playbook on big sur. alex tested during the call a ansible 2.10, python 3.9 and big sur. seemed to be going well.
    vii. https://github.com/Islandora/documentation/issues/1712 - issue to work on ISLE 8 documentation - basically need to humanize the readme. this is an outline of the top sections. 
    viii. https://github.com/Islandora/documentation/issues/1713 - melissa made a video on how to post an issue. cary will work on a footer to link out to make an issue. 
    ix. https://github.com/Islandora/documentation/issues/1715 - could be as simple as updating the label for those typed relation fields. eli will look up where this lives in controlled_access_terms. someone should respond to this person.
2. PRs
    i. https://github.com/Islandora/islandora/pull/809 - went through upgrade_status and code sniffer improvements, now going through the tests without the `--suppress-deprecations` flag. eli will let people know when it's ready to be tested.
    ii. https://github.com/Islandora/documentation/pull/1672 - this can be merged - rosie merged. 
    iii. https://github.com/Islandora/islandora/pull/808 - new condition in context, basically being able to filter on a node being referenced in a particular field. danny might ask for a unit test as well as a human needs to test it. some discussion around naming.
    iv. https://github.com/Islandora/islandora/pull/810 - adds to model terms. danny wants to see if there is additional stuff from Born Digital that we can gather in relation to these terms - like display stuff, but that could potentially be theme related (which they haven't released yet). waiting on the merge until further discussion.
    v. https://github.com/Islandora/Crayfish/pull/109 - last piece from the ISLE sprint. seth has approved and tested. codecov popped but that's not a strict requirement. needs a merge. this is kind of a pre-step to removing gemini. but for now it'd allow you to move gemini to a new domain without actually updating all the URLs, you'd just change the config value. 