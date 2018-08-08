## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Daylight Time US (UTC-4)
* Zoom link: https://zoom.us/j/203396828
* IRC:
  * Join the #islandora chat room via [Freenode Web IRC](http://webchat.freenode.net/) (enter a unique nick)
  * Or point your IRC client to #islandora on irc.freenode.net

## Attendees
- Daniel Lamb
- Melissa Anez
- Ann McShane
- Andrija Sagic 
- Jared Whiklo
- Jonathan Green
- Paul Clifford
- Rosie LeFaive
- Seth Shaw

## Agenda

1. Travis approves of the Flysystem PRs
    1. Install PR (for testing): https://github.com/Islandora-Devops/claw-playbook/pull/72
    1. https://github.com/Islandora-CLAW/islandora/pull/92
    1. https://github.com/Islandora-CLAW/Alpaca/pull/51
    1. https://github.com/Islandora-CLAW/openseadragon/pull/5
    1. https://github.com/Islandora-CLAW/Crayfish/pull/48
    1. https://github.com/Islandora-CLAW/islandora_image/pull/24 (depends on https://github.com/Islandora-CLAW/islandora/pull/92 getting merged before tests will pass)
1. Migration Sprint Planning Document: https://docs.google.com/document/d/1MrdiukTePa6iRg0yknF9DnM1rI_sHZ_Qz_yS8xmAsAo/edit?usp=sharing

## Minutes

1. FlySystem stuff Needs testing. Last hugely breaking massive pull request, we hope!
1. New sprint planning document! 
- Sample MODS file and included. 
- Still Planning to have one entity for the "object" and a separate content type for entities. Flattening everything else.
- Seth shaw has an Access Control Terms module / that could be included/rolled in: https://github.com/seth-shaw-unlv/controlled_access_terms
- to implement schema.org's subtypes, you have to create a separate bundle for each one that you implement 
- Discussed issues with trying to have a field (with a dropdown) that maps directly to rdf:type (the rdf module maps bundles to fields)
