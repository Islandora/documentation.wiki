## Time/Place

This meeting is held virtually via Zoom, with an open channel for chatter on Slack. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Standard Time US (UTC-5)
* Zoom link: https://zoom.us/j/97345581392
* Join us on the Slack Islandora 8 Channel https://islandora.slack.com/archives/CM5PPAV28

## Attendees
* Daniel Lamb
* Melissa Anez
* Annie Oelschlager
* Alexander O'Neill
* Don Richards
* Cary Gordon
* Eli Zoller
* Jared Whiklo
* Jordan Dukart
* Kristina Spurgin
* Seth Shaw
* Willow Gillingham
* Nat Kanthan :star: :muscle:

## Agenda

1. Open Meeting: Feb 23rd 10 Eastern
1. [Release Document](https://docs.google.com/document/d/1ueFohEjuXzpOvKW2u5WZnrZzGZtnHT_FKljZ1iUg3XQ/edit)
1. Issue Roundup
    1. https://github.com/Islandora/documentation/issues/1764
1. PR Roundup
    1. https://github.com/Islandora/islandora/pull/822
    1. _Feel free to add any PRs you'd like to have addressed_
1. _Feel free to add agenda items..._

(Last 10 Minutes): Roundtable
## Notes
* Open Meeting: Feb 23rd 10 Eastern - All welcomed 
* [Release Document](https://docs.google.com/document/d/1ueFohEjuXzpOvKW2u5WZnrZzGZtnHT_FKljZ1iUg3XQ/edit)
    * Semantic versioning 
    * Aiming to support multiple Drupal versions
    * Not all modules need to be released each time!
    * Open for comment
* [Islandora link headers grow unbounded](https://github.com/Islandora/documentation/issues/1764)
    * Currently, Islandora tries to expose entity relations through link headers, this is causing header buffer size limit related issues
    * Options: remove unnecessary link headers; push it to body of the request; make it optional 
    * We should definitely de duplicate link headers 
    * No known clients are using headers the entity relations link headers
    * Most clients would look up the json/jsonld to traverse additional info
* Round-table (people are working on several areas)
    * Melissa is leaving :(
    * theming
    * archivespace integration
    * Advanced Access and Roles Access Control