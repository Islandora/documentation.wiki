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
  * Minnie Rangel described separate work on this, which is a more advanced option: database table ordering with Drupal book module; Drag and drop pages in book module to reorganize or organizing with form; Using prev next viewer; should still work, but require a swapped view
  * 12 levels for EAD aren't functional. Max is 9 with this plan.

1. Testing for 138...error with visibility of content types, Aaron mentioned seeing a similar error when parts of Ansible failed; Danny and Daniel will work together

1. https://github.com/Islandora-CLAW/CLAW/issues/1261 will also be worked on by Daniel

1. An issue related to text extraction is 1265; another easy ticket, just requires some terms added to a CSV (Jared)

1. Workload for paged content is all diviied up and expect to finalize working version in 2 weeks!

1. Rosie's feedback issues

1. Possible solution to the irritating tabs problem? https://github.com/Islandora-CLAW/CLAW/issues/1057 found by Mark...request tester. This is a last resort option, but we've tried everything else. 
  * Goal is to get this in by 1.1 (at latest by 1.2)
1. What makes something an Islandora type is that it has the fields to manage derivatives and content types, seeking clarity in the UI https://github.com/Islandora-CLAW/CLAW/issues/1255 
  * If you want to create a custom entity type, this will be how to identify it
1. Working on getting the same clarity on taxonomy terms (fields that point out to an authority source)

* Fairly free form
* Open to comment and suggestions
1. Issue to make background job success/failure more visible to end users: https://github.com/Islandora-CLAW/CLAW/issues/1257
1. Make these changes viewable in a dashboard: https://github.com/Islandora-CLAW/CLAW/issues/1258

