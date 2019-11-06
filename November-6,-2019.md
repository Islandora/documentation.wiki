## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Daylight Time US (UTC-4)
* Zoom link: https://zoom.us/j/203396828
* IRC:
  * Join the #islandora chat room via [Freenode Web IRC](http://webchat.freenode.net/) (enter a unique nick)
  * Or point your IRC client to #islandora on irc.freenode.net

## Attendees
- Danny Lamb
- Melissa Anez
- Aaron Birkland
- Alan Stanley
- Alexander O'Neill
- Brandon Weigel
- Chris Kellen
- Daniel Aitken
- Don Richards
- Eli Zoller :stars:
- Natkeeran
- Noella MacIntyre
- Rosie Le Faive
- Seth Shaw
- Willow Gillingham
- Yamil Suarez

## Agenda

1. Documentation Sprint Next Week (starts on Tuesday)
    1. [Sign Up Sheet](https://docs.google.com/spreadsheets/d/1s5GCs9zrJsXevOulyRehpC-wdn4ShOVvEeaHDN_A2eo/edit?usp=sharing)
    1. [Pick a page](https://docs.google.com/spreadsheets/d/1E-kRw9xE60CKK0qL1-phzeVKjEZu3qBKZ9d3LH1hDEE/edit?usp=sharing)
    1. [Doodle Poll for Kick-Off Meeting](https://doodle.com/poll/6bsu4cz358fnmdcz)
1. Islandora/Fedora Camp [CFP](https://docs.google.com/forms/d/e/1FAIpQLScAqd_7QQd5z6b_3tn20Pa3DMpH8pOFmIvfwh7BTBlVeN8dMg/viewform?usp=sf_link)
1. Islandora Beacon (service that sends basic info about an Islandora instance to the Islandora Foundation)
1. Issue Roundup
    1. [Condition plugins are sometimes being double-negated](https://github.com/Islandora/documentation/issues/1325)
    1. [Use Case: Index to Secondary Public Triplestore](https://github.com/Islandora/documentation/issues/1324)
1. ... (feel free to add agenda items)

## Minutes
1. Documentation Sprint Next Week (starts on Tuesday)
    1. [Sign Up Sheet](https://docs.google.com/spreadsheets/d/1s5GCs9zrJsXevOulyRehpC-wdn4ShOVvEeaHDN_A2eo/edit?usp=sharing) - you can still sign up
    1. [Pick a page](https://docs.google.com/spreadsheets/d/1E-kRw9xE60CKK0qL1-phzeVKjEZu3qBKZ9d3LH1hDEE/edit?usp=sharing) - the earlier the better
    1. [Doodle Poll for Kick-Off Meeting](https://doodle.com/poll/6bsu4cz358fnmdcz)
1. Islandora/Fedora Camp [CFP](https://docs.google.com/forms/d/e/1FAIpQLScAqd_7QQd5z6b_3tn20Pa3DMpH8pOFmIvfwh7BTBlVeN8dMg/viewform?usp=sf_link) - submit your proposals for presentations now. Schedule will be determined after this closes (on Nov 30 2019).
1. Islandora Beacon (service that sends basic info about an Islandora instance to the Islandora Foundation)
    1. it would benefit the foundation if we could get some sort of basic statistics on islandora sites 
    1. apparently drupal does this somehow already, in the update_status module. under the guise of checking if your site is out of date, it pings back to drupal. 
    1. not sure how it would be technically implemented - could be like a cron task that pushed to a main islandora server
    1. desire to have this be opt-in/opt-out with clarity around exactly what type of data would be sent. also might be possible to customize which data gets sent.
    1. some people might be concerned about this so maybe opt-in is the best route to go. could also be a concern for GDPR-type 
    1. update_status might provide useful hooks already like `hook_update_projects_alter`
1. Issue Roundup
    1. [Condition plugins are sometimes being double-negated](https://github.com/Islandora/documentation/issues/1325) - an into an issue where the negate checkbox essentially wasn't working on new contexts with the node has term condition. danny thinks it should be a simple fix. might be here: https://github.com/Islandora/islandora/blob/8.x-1.x/src/Plugin/Condition/NodeHasTerm.php#L170-L185
no one quickly claimed it so its out there for anyone who wants to work on it.
    1. [Use Case: Index to Secondary Public Triplestore](https://github.com/Islandora/documentation/issues/1324) - in theory we could query the json-ld endpoint as an anonymous user instead of the fedoraAdmin user so that drupal handles filtering out all of the data that you don't want in a public triplestore. this means the field permissions are being reflected in the json-ld endpoint. authentication happens now in the triplestore indexer with the JWT token, so this have to be changed. then possible that the sparql endpoint would/could be proxied by drupal.
1. Other Outstanding PRs
    1. [versioning](https://github.com/Islandora/documentation/issues/740) - seth will jump in to test versioning again after another push from eli on media versioning. (https://github.com/Islandora/islandora/pull/733, https://github.com/Islandora/Alpaca/pull/61, https://github.com/Islandora/Crayfish/pull/74)
    1. [videojs](https://github.com/Islandora/documentation/issues/1003) - PR is up from Nat, seth will try it again. danny will test this one as well (https://github.com/Islandora/islandora/pull/743)
    1. [multitenancy](https://github.com/Islandora/documentation/issues/926) - separating fedora containers - PR(s) with Jared - need to check with jared since PRs need to be tested together. nat will add instructions for testing them together. might be a playbook PR. (https://github.com/Islandora/islandora/pull/742, https://github.com/Islandora/Alpaca/pull/65, https://github.com/Islandora/Crayfish/pull/88, https://github.com/Islandora/Crayfish-Commons/pull/36)
    1. [fits](https://github.com/Islandora/documentation/issues/934) - that [PR](https://github.com/Islandora-Devops/islandora-playbook/pull/129) is out. lets try to get that in soon. we need another person to test this out again.
    1. MODS mappings in islandora_default and contolled_access_terms - MIG and Rosie (and Seth) working on these https://github.com/Islandora/islandora_defaults/pull/5 and https://github.com/Islandora/controlled_access_terms/pull/35 
    1. [migrate rollback PR](https://github.com/Islandora/islandora/pull/741) is also open and waiting for a reviewer
    1. PR from dan incoming with a fix for a typo in variable name