## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Standard Time US (UTC-5)
* Zoom link: https://zoom.us/j/203396828
* IRC:
  * Join the #islandora chat room via [Freenode Web IRC](http://webchat.freenode.net/) (enter a unique nick)
  * Or point your IRC client to #islandora on irc.freenode.net

## Attendees
- Danny Lamb
- Melissa Anez ☃️ 
- Mark Jordan 
- Aaron Birkland
- Don Richards
- Jared Whiklo
- Jonathan Green
- Minnie Rangel
- Rachel Tillary
- Seth Shaw

## Agenda

1. Islandora [version Support Timeline](https://islandora.ca/content/islandora-7-and-8-version-support-timeline)
1. Say it with us: **Islandora 8**
1. [Mission Statement up for community review](https://docs.google.com/document/d/1CXpwBsolN7yRIzt5_V6rJF9sgHgWcSU3JBfndGgYCeM)
1. [Anyone out there with D8 multi-site experience?](https://groups.google.com/forum/#!topic/islandora-dev/DS4-0b00rCs)
1. https://github.com/Islandora-CLAW/CLAW/issues/1022
1. https://github.com/Islandora-CLAW/CLAW/issues/1023
1. https://github.com/Islandora-CLAW/CLAW/issues/1024
1. ... (feel free to add agenda items)

## Minutes

1. versions: We've got a timeline! Drupal 7 and 8 have the same EOL. 8 to 9 is supposed to just be a bump, not a break, so it should be much easier than 7 to 8. Our 7 timeline extends six months beyond Drupal for security fixes, but that's JUST ISLANDORA. We can't cover the Drupal support.
2. Islandora 8 is a real thing now. We need to work on changing how we refer to it. This does NOT affect the version numbering, which is going to be semantic versioning.
3. The IF has a proposed Mission Statement, if you would like to comment. A suggestion to make it a Vision, Values, and Mission statement (maybe for 2019/2020?)
4. Drupal 8 and multisites. May be replaced by a more devops approach in Islandora 8? Looking for anyone with real experience. There are many Islandora groups/consortia using this approach, so we need to make sure we can replicate the experience of using Drupal 7 multi sites to support multiple clients, even it the means end up being different in Islandora 8.
5. Issue 1022. Going ok, Ticket closed. Might need a warning in the docs about the wall of red text and the fail(ok). There's a drupla.org ticket that may fix this once resolved.
6. Issue 1023. Important for the release. In Fedora 4, external content wasn't in the API, so we "made it work." Fedora 5 lets us do it properly, so it's time to take advantage of it, so we don't make people re-index post-release. This will also make our triples better.
7. Issue 1024. audio derivative has video/mp4 mime type. Fine during testing, but showing up in Claw Playbook build. Not sure where it is coming from at this point. The derivative ares fine, but the mimetype field is getting set wrong. Maybe something baked in to Homarus? Something in the config?

**Extra-ten-minutes-of-meeting discussion:**

Question: EDTF standard released at the end of November. Our current Controlled Access terms only supports through level 1. Some of level 2 was in MODS previously. Is there a plan to get us to EDTF Level 2?

[There is](https://github.com/Islandora-CLAW/CLAW/issues/995)! There's an open ticket and pull request 🎉 

Question: Is anyone working on multiligual?

Yes! Natkeeran at UTSC, Zoly in Hungary. The software isn't as harmonious with it as we'd like, but more than one early adopter has this need, so we'll get there. There's a [meta-isse](https://github.com/Islandora-CLAW/CLAW/issues/939) to track this.


