## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Daylight Time US (UTC-4)
* Dial-in Number: (641) 715-3570
  * Participant Code: 304589#
  * International numbers: [[Conference Call Information]]
  * Web Access: https://www.freeconferencecallhd.com/wp-content/themes/responsive/flashphone/flash-phone.php
* IRC:
  * Join the #islandora chat room via [Freenode Web IRC](http://webchat.freenode.net/) (enter a unique nick)
  * Or point your IRC client to #islandora on irc.freenode.net

## Attendees

* Danny Lamb
* Diego Pino
* Ed Fugikawa
* Jared Whiklo
* Melissa Anez 🌟 
* Nat Keeran
* Marcus Barnes
* Kim Pham
* Amanda Lehman
* Don Richards
* Jordan Fields

## Agenda
1. Issue #281 https://github.com/Islandora-CLAW/CLAW/issues/281
2. Issue #265 https://github.com/Islandora-CLAW/CLAW/issues/265
3. Can someone please merge this? https://github.com/Islandora-CLAW/CLAW/pull/399
4. Issue #396 https://github.com/Islandora-CLAW/CLAW/issues/396
5. Issue #398 https://github.com/Islandora-CLAW/CLAW/issues/398

## Minutes

1 & 2 - #281 - leftover from older sprint. The stack has moved out from under the CLAW lessons, so this should wait until things stabilize again. The Fedora 4 topics will probably stay relevant. Can reference this again later on. Will close for now. Don suggests exploring [GitBooks](https://www.gitbook.com/) as a resource for the docs in the future. [ReadtheDocs](https://readthedocs.org/) is also under consideration, from Kim's research. Tagging raises maintenance issues - will need good pre-planning. [This](https://help.github.com/articles/getting-permanent-links-to-files/) may help as well.

Kim suggests putting docs in a separate repo. Give every repo its own readme and automate linking between them. Jared wonders if this could be a useful case for submodules.

Don notes that GitHub.org itself may have some scripts to grab all markdown from a GitHub org and pull it together, which could be a good starting point.

Danny suggests we try a 'mock release' to test out how the interlinking will work and try to find a way that submodules can be useful. Work/discussion will continue on [#265](https://github.com/Islandora-CLAW/CLAW/issues/265).

3 - [#399](https://github.com/Islandora-CLAW/CLAW/pull/399) - Danny made a simple change to lock down Drupal version in the install. Would like to get it in so he can take it further. Would like to be at 8.2. Jared has tested. Nat will also try it out.

4 - [#396](https://github.com/Islandora-CLAW/CLAW/issues/396) - Use case from @rosiel concerning multisites. Danny is not sure how to do this without unbalancing the tree. Diego is thinking of the API-X method of doing selector-based sync. Using any RDF property to serve as the defining property of which side will get the sync. The big difference from Fedora 3 is that we are not filtering; we are doing the sync. Jared notes that for multisites who are billing for hosting, knowing how much space each site is using would be a necessary tool. Diego notes that even the other way would just measure RDF resources, not binary resources. Very difficult use case to solve. Fedora doesn't have a native way to get usage percentage. 

Danny notes the new Modeshape does not need a pear tree (pair tree? How many partridges are involved?). There is a lot we don't know about what happens on the large scale. Jared suggests we ask Nick to do some testing with his performance & scaling infrastructure. 

There are fundamental questions (arising from permissions conversation) about what we store in Fedora versus Drupal. The idea of being able to rebuild the Drupal site from Fedora is nice; can we do it with things like permissions? WebAC is less granular than Drupal. Do we back up all website things in Fedora, or just the binaries for our repository objects? **This will not be simple.**

Maybe we need our own pid minter. Workspaces we an idea in Fedora 4 development, but no one picked up the work so it didn't happen.

Final consensus: We have ideas, but we don't know the **best** way to do this. Tabled for now. 

5 - [#398](https://github.com/Islandora-CLAW/CLAW/issues/398) - ran out of time. Will discuss next week.