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
* Melissa Anez
* Diego Pino
* Nigel Banks
* Mark Cooper
* Ed Fujikawa
* Ben Rosner
* Daniel Lamb
* Jared Whiklo :star: 

## Agenda

1. Sprint updates
2. Updates on Ansible work
3. Transactions
4. Monthly meeting for Fedora 4 IG
5. [Issues](https://github.com/Islandora-CLAW/CLAW/issues)
6. [Use cases](https://github.com/islandora-interest-groups/Islandora-Fedora4-Interest-Group/issues)
7. Drupal 8

## Minutes

[irc log](http://irclogs.islandora.ca/2016-01-20.html)

1. Work for sprint 2 focuses on the main ticket #132, as well as carry-over tickets #127 and #128. Lastly is the
index triplestore from Drupal (#100) based on work Danny did supported by discoveryGarden and University of Manitoba.

  * New PR from Diego to restructure Resource Service to use ServiceProviders and CollectionProviders - https://github.com/Islandora-CLAW/CLAW/pull/135

  * Able to mount routes from Resource service in Collection service without having to have a Resource service running.
DiegoPino found it slightly slower during run-time, but might have be his computer bogging down.

  * Is it bootstrapping the full app on first request?

  * Twig and YAML config can be configured prior to calling the ResourceService.

  * Middleware had to be made into protected functions and added to each route.

  * Wants to keep the old ResourceService to have an example of a small service.

  * How do we share these libraries without the config and index.php? To be researched, probable need to separate the libraries and "app" into two packages. For now, leave it as it is. Possible option is separate distributions.

  * Allowing different input types of full RDF, JSON-LD, or just certain parameters. Parse the input and check for UUID, if it doesn't exist add it. 
  * Continue using Twig for templating to create our SPARQL queries.

  * Release of Fedora 4.5.1 - Nick, Esme Cowles, and Andrew Woods are performing release manager duties, just waiting on some last minute updates from Esme Cowles.

  * This is the first release without all the components and instead relies on the [Component Compatibility Matrix](https://wiki.duraspace.org/display/FF/Component+Compatibility+Matrix) for all non-released components.

2. Cleaning out and confirming, squashing commits. Should have something to test shortly.

3. Fedora is looking for use cases around Transactions.
  * Atomic Isolated Durable and eventually Consistent would be fine for our uses.
https://wiki.duraspace.org/display/FF/Islandora+CLAW+Transaction+Use+Case
  * Danny says "It's fine...it's fine."

4. Fedora 4 IG calls, should we have them? Should we push them to the Fedora Tech Call? 
  - The CLAW call covers the Islandora to Fedora 4 development.
  - We no longer need the Fedora 4 IG calls.

7. Drupal 8 still waiting on us to finish the prospectus.