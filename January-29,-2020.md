## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Standard Time US (UTC-5)
* Zoom link: https://zoom.us/j/203396828
* Join us on the Slack Islandora 8 Channel https://islandora.slack.com/archives/CM5PPAV28

## Attendees
* Debbie Flitner
* Eli Zoller
* Willow Gillingham
* Alan Stanley
* Don Richards
* Bethany Seeger :stars:
* Jonathan Green
* Jared Whiklo
* Noella MacIntyre
* Mark Jordan
* Gavin Morris
* Cary Gordon

## Agenda

1. Upcoming Islandora/Fedora Camp
1. Welcoming our newest committer: Alan Stanley! :tada: 
1. The Testing Sprint Commences
    1. [Sign up sheet](https://docs.google.com/spreadsheets/d/1s5GCs9zrJsXevOulyRehpC-wdn4ShOVvEeaHDN_A2eo/edit#gid=311132370)
    1. [Test Cases](https://docs.google.com/spreadsheets/d/1K0OlrN4xE-jRKX7-zJCFhL980YjQBQZyKqqCGyScyZ8/edit#gid=0)
    1. [Testing sandbox](http://138.197.139.139)
        1. User: admin
        1. Password: ChickenCacciatore
1. Triaging Issues:
    1. https://github.com/Islandora/documentation/issues/1409
    1. https://github.com/Islandora/documentation/issues/1407
    1. https://github.com/Islandora/documentation/issues/1403
    1. https://github.com/Islandora/documentation/issues/1398
    1. https://github.com/Islandora/documentation/issues/1396
    1. https://github.com/Islandora/documentation/issues/1395
    1. https://github.com/Islandora/documentation/issues/1391
    1. https://github.com/Islandora/documentation/issues/1366
    1. https://github.com/Islandora/documentation/issues/1361
    1. https://github.com/Islandora/documentation/issues/1352
    1. https://github.com/Islandora/documentation/issues/1335
    1. https://github.com/Islandora/documentation/issues/1325
    1. https://github.com/Islandora/documentation/issues/1328
    1. https://github.com/Islandora/documentation/issues/1325
    1. https://github.com/Islandora/documentation/issues/1322
    1. https://github.com/Islandora/documentation/issues/1313
    1. https://github.com/Islandora/documentation/issues/1309
    1. https://github.com/Islandora/documentation/issues/1308
    1. https://github.com/Islandora/documentation/issues/1294
    1. https://github.com/Islandora/documentation/issues/1293
    1. https://github.com/Islandora/documentation/issues/1291
    1. https://github.com/Islandora/documentation/issues/1285
    1. https://github.com/Islandora/documentation/issues/1274
    1. https://github.com/Islandora/documentation/issues/1269
    1. https://github.com/Islandora/documentation/issues/1267
    1. https://github.com/Islandora/documentation/issues/1266
    1. https://github.com/Islandora/documentation/issues/1260
    1. https://github.com/Islandora/documentation/issues/1252
    1. https://github.com/Islandora/documentation/issues/1246
    1. https://github.com/Islandora/documentation/issues/1243
    1. https://github.com/Islandora/documentation/issues/1242
    1. https://github.com/Islandora/documentation/issues/1237
    1. https://github.com/Islandora/documentation/issues/1228
    1. https://github.com/Islandora/documentation/issues/1226
    1. https://github.com/Islandora/documentation/issues/1187
    1. https://github.com/Islandora/documentation/issues/1181
    1. https://github.com/Islandora/documentation/issues/1180
    1. https://github.com/Islandora/documentation/issues/1153
    1. https://github.com/Islandora/documentation/issues/1149
    1. https://github.com/Islandora/documentation/issues/1118
    1. https://github.com/Islandora/documentation/issues/1095
    1. https://github.com/Islandora/documentation/issues/1076
1. _Feel free to add agenda items..._

## Notes
1. Islandora / Fedora camp - sign up now if you're planning on going, since they are close to reaching the limit for participants
1. Welcome, Alan Stanley, as new committer! 
1. *Testing for sprint can start now.*  A few things popped up at the end of getting ready, but things are fixed now.  8.8.1 Drupal version is in this, which is the latest Drupal version. Drush 9 instead of 10, as there were some issues with Drush 10 and Drupal Features. Islandora playbook from Dev will give you this new setup. Also can use the online sandbox, listed above. 
1. Still accepting testers - for small or large number of use cases.  Put your name next to the use case(s) you're testing. 
1. Code freeze -the installer doesn't necessarily get frozen at the same time as the Modules.  Consider, for next time, locking down the installer and then looking at the software in it.  
1. Issues
    1. https://github.com/Islandora/documentation/issues/1409
        1. mostly cleaning up things
        1. This ticket is in a grey area - as the installer isn't necessarily frozen. 
    1. https://github.com/Islandora/documentation/issues/1407
        1. 3GB is hard to run with, as camel and tomcat need a lot.
        1. Maybe we want a range listed in the docs, versus just saying 4GB
        1. Maybe do this dynamically via vagrant?
        1. Framing of discussion: this is for a development environment, should look at what production instances need. 
        1. Seth described that most are doing a split server setup in production:
            1. Drupal / Cantalope on one server and            (less robust setup)
            1. Karaf/Fedora/Microservices on separate machine. (more robust setup)
        1. Maybe create a matrix of recommendations based on different scenarios (dev vs production)
        1. Make sure the docs say 4GB in README.md and add more information to the installation document. 
        1. https://drupal.psu.edu/blog/post/dynamic-memory-allocation-vagrant-virtual-machines-windows-hosts
        1. An issue will be made to look at what logic might be put into vagrant setup to help with this. 
    1. https://github.com/Islandora/documentation/issues/1403
        1. Ubuntu uses python3 but then installs python 2 on top of that
        1. Xenial has python 2, Bionic is python 3
        1. Keep this one, it should be easy and benign to fix. 
    1. https://github.com/Islandora/documentation/issues/1398
        1. Needed for Islandora / Fedora workshop to access Fedora directly
        1. Bethany will test it. 
    1. https://github.com/Islandora/documentation/issues/1396
        1. Definitely worth fixing now. 
    1. https://github.com/Islandora/documentation/issues/1395
        1. Documentation fix - which could include how to have it there and how to remove it (in both jsonld and milliner)
    1. https://github.com/Islandora/documentation/issues/1391 - CLOSED 
    1. https://github.com/Islandora/documentation/issues/1366
        1. Pretty important to fix. Tricky issue.  Should fix now
        1. Need to do some sanitization of file names
            1. Good to be able to get the original filename back. There is a field, unknown if it's used. Not automatically populated.  It might be hard to do this, possible, but tricky.
            1. Maybe do this via Ajax to populate the form
            1. Be aware that folks are doing batch ingests which might take a different path.
            1. Add examples to ingest csv
    1. https://github.com/Islandora/documentation/issues/1361
        1. Small change.  Jared will test this. 
    1. https://github.com/Islandora/documentation/issues/1352
        1. Many of these docs can be deleted. Someone could look through and weed out the old stuff. 
        1. Purely documentation and easy to include in milestone. 
    1. https://github.com/Islandora/documentation/issues/1335
        1. Mark will look at this and report back. 
    1. https://github.com/Islandora/documentation/issues/1325
        1. Halfway fixed.
        1. There are other PRs where we repeat this pattern where it's not necessary (you don't need to call $this->isNegated()). 
        1. Easy fix - removing isNegated from where it's in the condition plugins
    1. https://github.com/Islandora/documentation/issues/1328
        1. Be great to fix this. Debbie has the CSS for it. 
    