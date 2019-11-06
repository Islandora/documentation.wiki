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