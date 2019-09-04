## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Daylight Time US (UTC-4)
* Zoom link: https://zoom.us/j/203396828
* IRC:
  * Join the #islandora chat room via [Freenode Web IRC](http://webchat.freenode.net/) (enter a unique nick)
  * Or point your IRC client to #islandora on irc.freenode.net

## Attendees

- Melissa Anez
- Aaron Birkland
- Alan Stanley
- Alexander O'Neill
- Chris Kellen
- Daniel Bernstein
- Debbie Flitner
- Eli Zoller
- Jonathan Green
- Mark Jordan
- Jared Whiklo
- Minnie Rangel
- Tammy Wolf
- Tillay :stars:
- Tommy Keswick

## Agenda

1. Paged Content Sprint
    1. Meta-Issue: https://github.com/Islandora-CLAW/CLAW/issues/932
        1. https://github.com/Islandora-CLAW/CLAW/issues/1261
        1. https://github.com/Islandora-CLAW/CLAW/issues/1262
        1. https://github.com/Islandora-CLAW/CLAW/issues/1263
        1. https://github.com/Islandora-CLAW/CLAW/issues/1264
        1. https://github.com/Islandora-CLAW/CLAW/issues/1265
        1. https://github.com/Islandora-Devops/claw-playbook/pull/138
1. Issues based on @rosiel's feedback
    1. Possible solution to the irritating tabs problem? https://github.com/Islandora-CLAW/CLAW/issues/1057
    1. https://github.com/Islandora-CLAW/CLAW/issues/1255
    1. https://github.com/Islandora-CLAW/CLAW/issues/1257
    1. https://github.com/Islandora-CLAW/CLAW/issues/1258
1. ... (feel free to add agenda items)

## Minutes
1. Review of paged content project plan
  * Single parent, single ordering; simplest use case
  * Sequence number in RDF
  * Escalate into multiple lists in RDF if multiple ordering is needed
  * Last issue is to add a paged content and page term to signify difference between OCR and non-OCR
  * Minnie Rangel described separate work on this, which is a more advanced option: database table ordering with ??? auto-increment the weight? Drag and drop pages in book module to reorganize; Using prev next viewer; should still work, but require a swapped view
  * 12 levels for EAD aren't functional. Max is 9 with this plan.

1. Testing for 138...error with visibility of ??, Aaron mentioned seeing a similar error when parts of Ansible failed; Danny and Daniel will work together

1. https://github.com/Islandora-CLAW/CLAW/issues/1261 will also be worked on by Daniel

1. An issue related to text extraction is 1265; another easy ticket, just requires some terms added to a CSV (Jared)

1. Workload for paged content is all diviied up and expect to finalize working version in 2 weeks!

Rosie's feedback issues

1. Possible solution to the irritating tabs problem? https://github.com/Islandora-CLAW/CLAW/issues/1057 found by Mark...request tester. This is a last resort option, but we've tried everything else. JavaScript is applying the CSS property?
Islandora_object type?


