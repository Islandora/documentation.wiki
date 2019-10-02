## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Daylight Time US (UTC-4)
* Zoom link: https://zoom.us/j/203396828
* IRC:
  * Join the #islandora chat room via [Freenode Web IRC](http://webchat.freenode.net/) (enter a unique nick)
  * Or point your IRC client to #islandora on irc.freenode.net

## Attendees
- Melissa Anez
- Daniel Lamb
- Minnie Rangel
- Alan Stanley
- Alex Kent
- Chris Kellen
- Daniel Aitken
- Debbie Flitner
- Don Richards
- Eli Zoller
- Jared Whiklo :stars:
- Minnie Rangel
- Noella MacIntyre
- Rosie Le Faive
- Seth Shaw

## Agenda

1. [Moving forward with Islandora 8](https://docs.google.com/document/d/1fKynWjP7d-g16Eh0AMBvWXPnasJie-xEzmzajukhUww) - new documentation and some ideas about how to explain 'objects'
1. [CLAWdit](https://github.com/Islandora-CLAW/CLAW/issues/1267) is underway! More [Auditors](https://docs.google.com/spreadsheets/d/10KUQGfDP5x4uHnvkVtz8EV_S0pjLFxrJqSYhcMf7-C0) needed.
1. Need to get https://github.com/Islandora-Devops/claw-playbook/pull/143 in so I can slice a VM for Islandoracon.
1. Issue Roundup
    1. https://github.com/Islandora-CLAW/CLAW/issues/1285
    1. https://github.com/Islandora-CLAW/CLAW/issues/1286
    1. https://github.com/Islandora-CLAW/CLAW/issues/1287
    1. https://github.com/Islandora-CLAW/CLAW/issues/1288
    1. https://github.com/Islandora-CLAW/CLAW/issues/1290
    1. https://github.com/Islandora-CLAW/CLAW/issues/1291
1. ... (feel free to add agenda items)

## Minutes
1. Document was the output of Alex's own learning process and how he was relating his Islandora 7 knowledge to Islandora 8.
1. Need a couple auditors and maintainers, several people will be available after IslandoraCon.
1. Test the claw-playbook please, need to cut conference VMs.
1. Issues
    1. Need some help getting Ubuntu imagemagick to work with JP2, using a distribution from Lyrasis but it is not seemingly working with JP2s. Works fine in Centos 7. 
    1. Only rdf:type is mapped to some other thing via the JsonLd Alter hooks. We do this to allow the same "object" to have different rdf based on some selection in the fields. It was an expectation that the "external uri" for taxonomy terms would be the thing that is output but currently we use the Drupal node.
    1. Alpaca is **not** Java 11 compatible...yet!
    1. Is there anyone with a non-standard use case that might cause an issue for the suggested solution. Sounds like Paragraphs will not cause a problem at this time.
    1. Newbie simple ticket to avoid a later large amount of work.
    1. FedoraAdmin is a required role to create objects in their Fedora. But if you don't have that role, you will cause havoc when you try to add a media. Not havoc per se but you'll have problems. Only affects the list of available media types when clicking the "Add Media" button from a node.