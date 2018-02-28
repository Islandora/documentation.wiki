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
* Jared
* Natkeeran
* Diego
* Yamil
* Marcus
* Rosie
* Seth


## Agenda

1. Testing...there is plenty.
1. Multi-lingual translations.
1. ... (feel free to add agenda items)

## Minutes
1. There are a fair number of PRs out in the wild, might be good to have them looked at?
1. Each language generates its own dateCreated and author fields for each language. The dates are different. How do we want to deal with that? Perhaps as part of the new JSON-LD alter hook we add a reaction in Islandora to do this modification, then we have not pushed that into the JSON-LD logic.

     Would people want separate resources for separate languages? It seems possible as they have separate URIs for translations, but it appears that the JSON-LD.

     Currently Drupal is syncing to the triplestore with the format
```
<http://ip:8000/node/4?_format=jsonld> | schema:name | Language 1 Title
<http://ip:8000/ta/node/4?_format=jsonld> | schema:name | Language 2 Title
```

3. What is the best way of handling a multisite installation? Are the discussions here still valid? https://github.com/Islandora-CLAW/CLAW/issues/396