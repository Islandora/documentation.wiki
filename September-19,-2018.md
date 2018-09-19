## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Daylight Time US (UTC-4)
* Zoom link: https://zoom.us/j/203396828
* IRC:
  * Join the #islandora chat room via [Freenode Web IRC](http://webchat.freenode.net/) (enter a unique nick)
  * Or point your IRC client to #islandora on irc.freenode.net

## Attendees
- Daniel Lamb
- Alan Stanley
- Eli Zoller
- Jared Whiklo
- Minnie Rangel
- Natkeeran
- Paul Pound
- Paul Clifford
- Rachel Tillay :stars:
- Seth Shaw
- Yamil Suarez

## Agenda

1. Roadmap issues (still a few more left to make): https://github.com/Islandora-CLAW/CLAW/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+label%3ARoadmap+label%3A%22Meta+Issue%22+
    1. Surprisingly, we're not too far out from the original goals set forth by https://github.com/Islandora-CLAW/CLAW/issues/647
1. Recent activity
    1. https://github.com/Islandora-CLAW/CLAW/issues/924
    1. https://github.com/Islandora-CLAW/CLAW/issues/893
    1. https://github.com/Islandora-CLAW/CLAW/issues/920
    1. https://github.com/Islandora-CLAW/CLAW/issues/878
1. New Issues
    1. https://github.com/Islandora-CLAW/CLAW/issues/923
    1. https://github.com/Islandora-CLAW/CLAW/issues/931
1. ... (feel free to add agenda items)

## Minutes
1. Discussed options for zoom recording (when Melissa isn't available to record the calls).
1. Blog/promotions for Roadmap issues coming soon. Use roadmap and meta-issue tags on issues as appropriate.
1. [Meta-issues/use-cases](https://github.com/Islandora-CLAW/CLAW/issues/647) developed a few years ago are nearly all fulfilled!
1. Recent activity -- Thank you to all contributors! This was a great, productive week.
     1. [taxonomy_term.resource_types.default already exists](https://github.com/Islandora-CLAW/CLAW/issues/924). A mis-named config file was preventing install. This is resolved.
     1. [Create and populate a MARC Relators vocabulary](https://github.com/Islandora-CLAW/CLAW/issues/893) completed.
     1. [Support additional RDF types based on a configurable field](https://github.com/Islandora-CLAW/CLAW/issues/889) is in progress and will complete the task related to 893 as well.
     1. Remaining work on 893/889 issue is to create a GUI where instead of an auto-complete, you will soon be able to select other nodes in a form.
     1. Files can now be posted up to Drupal, so [Update to Drupal 8.6](https://github.com/Islandora-CLAW/CLAW/issues/920) will involve remove some of the unique code in current CLAW.
     1. Work on [Content Browser](https://github.com/Islandora-CLAW/CLAW/issues/878) is nearly complete. A file browser is a desirable feature as well, but likely less useful than a content browser for our purposes.

1. New Issues
    1. [Claw-playbook solr server configuation fail](https://github.com/Islandora-CLAW/CLAW/issues/923). 
         * Is the issue with Ubuntu 18.04, or with another dependency?
         * "For Beginners" in process (https://github.com/Islandora-Devops/claw-playbook/pull/74)
    1. [Unable to place blocks](https://github.com/Islandora-CLAW/CLAW/issues/931)
    1. [FITS](https://github.com/Islandora-CLAW/CLAW/issues/747)
    1. Dates questions from MIG Group. Seth-shaw...the EDTF accepts any plain text. The wigit if enabled will for the string to be EDTF compliant, and if you have EDTF then you can use the form-builder to change how it will be displayed. (https://github.com/Islandora-CLAW/islandora_demo/pull/2)
    1. Regarding the loss of key date attributes in the current mapping, Views would replace key date functionality, in theory, but there aren't any views that currently require a "key" date.

Related Note: When this ticket is resolved (https://github.com/Islandora-CLAW/CLAW/issues/921) it will be easier to vagrant up a machine with new features.
