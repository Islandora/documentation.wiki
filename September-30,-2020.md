## Time/Place

This meeting is held virtually via Zoom, with an open channel for chatter on Slack. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Standard Time US (UTC-5)
* Zoom link: https://zoom.us/j/97345581392
* Join us on the Slack Islandora 8 Channel https://islandora.slack.com/archives/CM5PPAV28

## Attendees
* Danny Lamb
* Melissa Anez
* Alan Stanley
* Nguyen Huynh
* Seth Shaw
* Jordan Dukart
* Mark Jordan
* Natkeeran
* Willow Gillingham
* Eli Zoller
* Aaron Birkland
* Jared Whiklo :star: :muscle: 
* Alexander O'Neill
* Hertzel Armengol
* Debbie Flitner
* Adam Vessey

## Agenda

1. Welcoming new committer Debbie Flitner! 
1. Welcoming new committer Alexander O'Neill
1. Issue Roundup
    1. https://github.com/Islandora/documentation/issues/1631
    1. https://github.com/Islandora/documentation/issues/1632
    1. https://github.com/Islandora/documentation/issues/1633
    1. _Feel free to add any issues you feel need to be addressed_
1. PR Roundup
    1. https://github.com/Islandora/documentation/pull/1596
    1. _Feel free to add any PRs you'd like to have addressed_
1. _Feel free to add agenda items..._

## Notes

1. Welcome Debbie 🎆 
1. Welcome Alex 🎆 
1. 
     1. No one has tried a full ansible build lately. Suggested fix might cause problems for instances built against AWS using their DB. Seems like @ruebot is missing the database type on the `ansible-playbook` command. Related PR on Matomo for remote setup should be merged too.
     1. How do we make a change log that is kept track of consistently. Drupal.org does it by requiring a new "node" which is linked to the issue and releases. Do we want to go to Drupal.org for the drupal modules? There is an initiative to move to a Github/Gitlab type workflow, a project can opt into it (DrupalSpoons - https://weitzman.github.io/blog/drupalspoons-announcement). Perhaps tags on the Github issue or PR to mark a breaking change.
     1. Replace the JSON-LD serializer with a Twig template? RDF module does not have a bunch of users so we are stuck with some limitations. Trying to be able to include RDF from multiple objects or having RDF that is different between the digital record of the thing and the thing itself. Some concerns about major changes to the current functionality and how to migrate current mappings. One end goal is having a single Fedora record for a large item (like a book) and not get pages into your Fedora. Schema.org has some powerful JSON-LD generators, could we use and bend it to our purposes. Just want to avoid stopping it from doing what it was designed for. Looking at the Metatag module which has some powerful configuration.
1.
     1. Jared needs to merge, and so he does.