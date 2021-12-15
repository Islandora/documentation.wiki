## Time/Place

This meeting is held virtually via Zoom, with an open channel for chatter on Slack. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Time US (UTC-5)
* Zoom link: https://zoom.us/j/97345581392
* Join us on the Slack Islandora Channel https://islandora.slack.com/archives/CM5PPAV28
   * Chair rota
      * Mark 
      * Melissa 
      * Danny 🪑
      * Rosie 
      * Seth 
      * Eli 

## Attendees
* Willow, Kirsta, Melissa, Seth, Rosie, Kristina, Nat, Jordan, Jared, Don, Adam, Matthew Lincoln, Alex, Kyle, Alan, Don

## Agenda

1. [Issue Roundup](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora+)
* Advanced Search Issue (Do you want a PR?)- https://github.com/Islandora/documentation/issues/2001 
* Newspaper - https://github.com/Islandora/islandora_defaults/pull/63
1. [PR Roundup](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora+is%3Apr)
1. Conclusion of the Sprint
* What needs a documentation ticket? 
1. Text to replace maintainers: "This is a 'core' Islandora module, which means that it is very important to the community (and not that you have to use it to run Islandora). It is maintained by the community. If you add an issue to the queue, please attend a [Tech call meeting](https://github.com/Islandora/documentation/wiki#islandora-8-tech-calls) or [join us on Slack to discuss](https://join.slack.com/t/islandora/shared_invite/zt-x7e0jj1x-C1pNzKrR7Fvs4QdQziPZ~g). 
1. Support for D8 - [Proposal from TAG](https://docs.google.com/document/d/1vNhGkjMKTUSlSmSc59McG2SgrIuqoVkP4vXWvA8FaZs/edit)
1. Anything from Roster?

## Topics Backlog

* Fix Chair Rota?
* What are workflows around releases that ensure testing, RCs, documentation, etc.
* Drupal.org - when and how? Who maintains the issue queue? How hard is it to clone things over? Where does the community want to be developing? Can we license everything the way Drupal.org wants it licensed?
* From Adam - Automatically create box? https://stackoverflow.com/questions/66261101/using-vagrant-on-github-actions-ideally-incl-virtualbox/66261102#66261102
* Islandora Labs needs cleaning
* How we should break up [Islandora Defaults](https://github.com/Islandora/islandora_defaults/) - [Document on this](https://docs.google.com/document/d/1ilcAqFJmV1tJeLbwUkajdr9I6OBlQ-6JVFMzcPpFPNA/edit)
* Protecting default/main branches
   - [Github's docs](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/defining-the-mergeability-of-pull-requests/about-protected-branches)
* Deprecation workflow
* Should we be testing against a single deployment method? (From Bethany)
* https://github.com/Islandora/documentation/issues/1941
* Handling EOL in the testing matrix (point to major rather than point versions)
* D10 requires PhP 8. What do with PhP dependencies in the stack. 

## Minutes

### Advanced Search Issue 

(Do you want a PR?)- https://github.com/Islandora/documentation/issues/2001 

UTSC has abstracted Advanced Search into a top-level module. Would need a pull request to remove as a child module. Kyle asks for evaluation and comment. Discussion if LSAP is required, and the consensus is that it is not required as this was existing code that is abstracted out. Do we transfer ownership now or later? Should this live in Drupal.org? 

Re: Advanced search next steps: 1. Testing (Alex will test!) 2. Bring repo to Islandora org on Github 3. Pull out submodule if it's good 4. discuss mirroring and moving forward later. 

### Newspaper 

https://github.com/Islandora/islandora_defaults/pull/63

Abstracting out the newspaper views. Next steps: 1. Testing (Seth will test!) 2. Bring repo to Islandora org on Github 3. Pull out submodule if it's good 4. discuss mirroring and moving forward later. 

Has an artifact file leftover from the editor (.swp binary file) needs to be stripped out (Nat will do it). Composer info file should include dependency and Nat will make required PRs - Info yaml in Islandora defaults will need to be changed. 

### Conclusion of the Sprint 

What needs a documentation ticket?  The [Backlog](https://github.com/orgs/Islandora/projects/6/views/1 ) reflects work completed during sprint (we believe). If you have completed sprint work that is not captured, please reach out to Kirsta 

### Maintainers

 "This module is maintained by the Islandora community. If you add an issue to the queue, please attend a [Tech call meeting](https://github.com/Islandora/documentation/wiki#islandora-8-tech-calls) or [join us on Slack to discuss](https://join.slack.com/t/islandora/shared_invite/zt-x7e0jj1x-C1pNzKrR7Fvs4QdQziPZ~g). We thank xxxx for previously maintaining this module."

Next steps: Kirsta to make a ticket with the text and https://docs.google.com/spreadsheets/d/1E7W0VNcBDsi8xM58KBa5UxvMgJoFNlrWLToFmFcHM2o/edit#gid=0 - Kristina will do some of this; Seth will help.  Ticket is here: https://github.com/Islandora/documentation/issues/2010

### Support for D8 

[Proposal from TAG](https://docs.google.com/document/d/1vNhGkjMKTUSlSmSc59McG2SgrIuqoVkP4vXWvA8FaZs/edit)

Gentle approach to removing 8 on a module-by-module basis. Approach was outlined as in the document.
The approach should be reviewed by interested parties and will be discussed in the new year. This should go out on the list for review - Rosie will send the email blast. 

Need to update testing matrix as lots of end of life happening (9.1 eol this month). For matrix we do major version rather than point version. Search API Solr does a good job and is an example to follow (Jordan's suggestion) 

### Docker PR and memory leak

See here: https://github.com/Islandora-Devops/isle-dc/pull/201

https://github.com/Islandora/documentation/discussions <-- Kirsta to migrate the topics roster here and then add a link to the new year agenda items. See you January 5th!