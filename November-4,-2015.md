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

* Nick Ruest
* Danny Lamb
* Melissa Anez
* Diego Pino

## Agenda

1. GitHub shuffle
2. Sprint Updates
3. Updating Karaf -- see: https://github.com/Islandora-Labs/islandora/issues/57#issuecomment-153082525
  * Leads to question, do we want to accept multipart/form-data directly from Drupal?  Should we not be exposing transactionality and provide a more appropriate rest api based on rdf and pcdm?  Shouldn't Drupal be responsible for converting it's own format into RDF? 
4. Talk about how if splitting pcdm:Objects into multiple Drupal entities could be a solution / API rethinking.
   * http://irclogs.islandora.ca/2015-11-04.html
   * EFQ, Bundles, how to abstract as granular as possible an Islandora Object
   * This could help to:
      * Allow Drupal management of permissions of resources inside each pcdm:Object
      * Update parts individually
      * Manage derivative workflow
      * Smaller messages
   * Would need a LDP services. Handle everything at drupal side as pcdm, let camel transform back and forth
   * Lost's of issues, questions.
5. Tickets
  * https://github.com/Islandora-Labs/islandora/issues/73
    * Leads to question: what goes where, and how do we get it there?  How do we adopt a derivative generation workflow that services both greenfield and upgrated content while still being flexible and extendable?
  

## Minutes
