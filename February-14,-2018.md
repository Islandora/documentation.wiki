## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 9:00am Eastern Daylight Time US (UTC-4)
* Dial-in Number: (641) 715-3570
  * Participant Code: 304589#
  * International numbers: [[Conference Call Information]]
  * Web Access: https://www.freeconferencecallhd.com/wp-content/themes/responsive/flashphone/flash-phone.php
* IRC:
  * Join the #islandora chat room via [Freenode Web IRC](http://webchat.freenode.net/) (enter a unique nick)
  * Or point your IRC client to #islandora on irc.freenode.net

## Attendees
- Jared Whiklo
- Natkeeran
- Seth Shaw
- Danny Lamb
- Marcus Barnes

## Agenda

1. ❤️ 💟 ❤️ 💟 ❤️ 
1. [Multiple metadata profiles](https://groups.google.com/forum/#!topic/islandora-dev/jlv0afJjNIw), https://github.com/Islandora-CLAW/CLAW/issues/799
    1.  What are our options?
        1. Create metadata fields, then manually add each metadata field to the content type
        1. Add metadata fields automatically with some tooling
        1. Create metadata profile bundles/paragraphs, modify jsonld (make it configurable) to populate the metadata fields directly under the object
        1. Any other ideas!
    1. Dublin Core Metadata Profile
    1. Metadata cross walk
1. https://github.com/Islandora-CLAW/CLAW/issues/798
1. https://github.com/Islandora-CLAW/CLAW/issues/799
1. https://github.com/Islandora-CLAW/CLAW/issues/768
1. Easy merge: https://github.com/Islandora-Devops/claw-playbook/pull/57
1. Needs review: https://github.com/Islandora-CLAW/islandora/pull/75
1. New PR: https://github.com/Islandora-CLAW/islandora/pull/76 
1. ... (feel free to add agenda items)

## Minutes
1. Heart emojis!!
1. Trying to figure out what steps we are going to take to add metadata profile or metadata fields to a content-type. Just trying to understand which way we are leaning towards. It seems we need to support multiple metadata profiles and some sort of crosswalk of profiles and some sort of optional selection of metadata profiles.

     Do we want to mash some data up as we move stuff over. The benefit is to make the tooling add this metadata during the migration. Also figure out how well this works with Drupal. A lot of things work in bizarre ways once you get it in there. The final direction is whatever people want.

     I think deleting a field would still have implications for changes to the schema.

     We want the basic metadata properties to show up under the object. One option is to model them as separate bundles or [Paragraphs](https://www.drupal.org/project/paragraphs) and when we check the json-ld we can check those properties but it could effect other serializers.
 
     How does paragraphs work with searching as building partial entities and adding them to a main entity. If your search returns the paragraph, can you get the parent "node".

     Thinking of all the different ways Islandora 7.x-1.x instances have customized their searches. They will want to be able to do some of the same customization in Drupal 8.

     We don't really have a set of DC fields are ready. For 7.x-2.x it was all text, because DC is anything but DCTERMS is object properties. 

     We are mapping/modelling in Drupal a graph to be pushed into Fedora.

     There are some gaps between what you need/get for RDF/LDP and what you need/get from Drupal.

     he extent of an object is still a fuzzy boundary. ORE sort of covers this use case, but it was developed before there were named graphs and perhaps we should be looking at using named graph.

     We could use named graphs in the triplestore, but we have to define what an "object" to contain within a named graph is.

     Metadata profile ie. my image has these fields with these values. We will need multiple metadata profiles for every institution. 

     Do we want to make a taxonomy for agents? Use the taxonomy term to transcend the bundles. The only difference between a taxonomy and a bundle is that a taxonomy gives you a hierarchy. So instead of making multiple bundles, you could tag a bundle with a taxonomy term and then you can access the hierarchy.

     Could we build views for the display and manage the relationships in the views.

     What types of PIDs are we minting? Drupal or Fedora. That really depends on what you are using your Fedora for.

__jared's note__: I think during some of that deep conversation I lost a lot of it as I was listening and not just transcribing. I apologize
