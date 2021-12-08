## Time/Place

This meeting is held virtually via Zoom, with an open channel for chatter on Slack. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Time US (UTC-5)
* Zoom link: https://zoom.us/j/97345581392
* Join us on the Slack Islandora Channel https://islandora.slack.com/archives/CM5PPAV28
   * Chair rota
      * Mark 
      * Melissa 🪑
      * Danny 
      * Rosie 
      * Seth 
      * Eli 

## Attendees
* Alan Stanley
* Jared Whiklo ⭐ 
* Seth Shaw
* Kristina Spurgin
* Kirsta Staplefeldt
* Melissa Anez
* Adam Vessey
* Nat Kathan
* Don Richards
* Alexander O'Neill
* Jordan Dukart
* Rosie Lefaive
* Daniel Lamb
* Kyle Huynh
* Yamil Suarez

## Agenda

1. [Issue Roundup](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora+)
1. [PR Roundup](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora+is%3Apr)
1. Don Richards: Adding Statuses for things that are waiting for review and pulling
1 .For information: [Sprint Planning Document](https://docs.google.com/document/d/1ekVh4ZppRrFnaGvpWhNk8QFHetXyo2jZFWwTr2tmk_0/edit#)
1. (from Roster) Review [DevOps Repo descriptions/dependencies](https://docs.google.com/spreadsheets/d/1aE_7whAM1SYvjpwF14eBcrqv3I1uH5OwBNGj5vKvIAM/edit#gid=0) / ticket https://github.com/Islandora/documentation/issues/1910
1. (from Roster) Review maintainers. [Current maintainers](https://docs.google.com/spreadsheets/d/1E7W0VNcBDsi8xM58KBa5UxvMgJoFNlrWLToFmFcHM2o/edit#gid=0)
1. Anything you want to add...

## Topics Backlog


* Fix Chair Rota?
* What are workflows around releases that ensure testing, RCs, documentation, etc.
* Drupal.org - when and how?
* From Adam - Automatically create box? https://stackoverflow.com/questions/66261101/using-vagrant-on-github-actions-ideally-incl-virtualbox/66261102#66261102
* Islandora Labs needs cleaning
* How we should break up [Islandora Defaults](https://github.com/Islandora/islandora_defaults/) - [Document on this](https://docs.google.com/document/d/1ilcAqFJmV1tJeLbwUkajdr9I6OBlQ-6JVFMzcPpFPNA/edit)
* Protecting default/main branches
   - [Github's docs](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/defining-the-mergeability-of-pull-requests/about-protected-branches)
* Deprecation workflow
* Should we be testing against a single deployment method? (From Bethany)
* https://github.com/Islandora/documentation/issues/1941

## Minutes
1. New tickets
     1. https://github.com/Islandora/documentation/issues/2000 - Covers work Kyle is doing to adapt some stuff from Born Digital theme to a more theme-agnostic style.
     1. https://github.com/Islandora/documentation/issues/1996 - It appears to be pulling from an incorrect field, but unclear who is using the existing setup. Easy answer is to pull from the date issued field.
     1. https://github.com/Islandora/documentation/issues/1994 - The plan is to [drop the reliance on migrate_tools](https://github.com/Islandora/islandora/pull/859) as the new Drush (version 10.4 or newer) has the required commands internal. Because these commands are now in Drush, you can't install a new version of Drush until you uninstall migrate_tools. You do lose the UI for migrate, but that UI is not that good. Merged in the meeting.
     1. https://github.com/Islandora/documentation/issues/1993 - This issue relates to the submitted PR.
     1. https://github.com/Islandora/documentation/issues/1991 - Remove the words "Fedora-based" from the Github descriptions. Will be passed up to Leadership group. Is this a technical issue? There is code in "core" that is specifically for Fedora. Should that be pulled to a sub-module or should some stay in core (like Flysystem) in-case you want to extend it.
1. PRs
     1. https://github.com/Islandora/controlled_access_terms/pull/75 - Could use review, Nat will take a look.
1. Adding statuses to sprint planning dashboard, this was handled with additional columns have been added to Kanban board.
1. https://github.com/Islandora/documentation/issues/1910 - some dev-ops things rely on other dev-ops things, this is figuring out what each repository is for and what dependencies it might have.
1. Review maintainers list - https://docs.google.com/spreadsheets/d/1E7W0VNcBDsi8xM58KBa5UxvMgJoFNlrWLToFmFcHM2o/edit#gid=0 Now that modules are dis-entangled from each other, so we need to refresh all maintainers at a set time or do we look at each individually. Do we remove maintainers and just have people handle issues. Add a generic statement where people could find support and remove the maintainer. Ex-officio because github provides data for commits.
     * no maintainers but a credit section
     * develop maintainer requirements and find them
     * have credits if no maintainer can be found.

     Kirsta will create some language to replace but wants to leave open pathways for people that want to maintain more control over their code. 
1. What is a core module? "Core" is anything important enough that we want to make sure it is maintained with certain requirements. It is not "required" to use, the "core" is more about it's importance to the community then to any specific installation. 
     


