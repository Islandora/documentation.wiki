## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Daylight Time US (UTC-4)
* Zoom link: https://zoom.us/j/203396828
* IRC:
  * Join the #islandora chat room via [Freenode Web IRC](http://webchat.freenode.net/) (enter a unique nick)
  * Or point your IRC client to #islandora on irc.freenode.net

## Attendees

- Rosie Le Faive 
- Alan Stanley
- Seth Shaw
- Mark Jordan
- Debbie Flitner
- Eli Zoller
- Melissa Anez
- Don Richards
- Chris Kellen
- Jared Whiklo
- Yamil Suarez
- Nat Kanthan



## Agenda

1. [Upcoming Webinars](https://groups.google.com/forum/?utm_medium=email&utm_source=footer#!msg/islandora/NtEcAwyHZgw/OMVfUnxiDQAJ)
    1. November 7th, 9:00 AM Eastern: Islandora 8 and Research Data Management at UPEI
    1. November 21st, 10:00 AM Eastern: Migrating from Islandora 7 to Islandora 8
1. Github Migration Complete
1. Documentation Sprint - November 11th - 22nd
    1. [Sign Up Sheet](https://docs.google.com/spreadsheets/d/1s5GCs9zrJsXevOulyRehpC-wdn4ShOVvEeaHDN_A2eo/edit?usp=sharing)
    1. [Pick a page](https://docs.google.com/spreadsheets/d/1E-kRw9xE60CKK0qL1-phzeVKjEZu3qBKZ9d3LH1hDEE/edit?usp=sharing)
1. [CLAWdit almost complete!](https://docs.google.com/spreadsheets/d/10KUQGfDP5x4uHnvkVtz8EV_S0pjLFxrJqSYhcMf7-C0/edit?usp=sharing)
    1. https://github.com/Islandora/Crayfish-Commons/pull/30
    1. https://github.com/Islandora/islandora/pull/739
1. Issue Roundup
    1. [Audio Thumbnails (super easy)](https://github.com/Islandora/documentation/issues/1298)
    1. [Versioning](https://github.com/Islandora/documentation/issues/740)
    1. [FITS](https://github.com/Islandora/documentation/issues/934)
1. ... (feel free to add agenda items)

## Minutes

1. Webinars upcoming! Both will require (free) registration, have question periods if you can make it live, and will be recorded and put on youtube.
    1. UPEI webinar will be the first of "here's what we're doing with it"! 
    1. Danny will demo migration tools (as requested from the Con)

1. We've moved! We've transferred all github repos to github.com/Islandora. There's some sort of tagging going on so that each repo has I7 or I8 tags. Islandora is the only one tagged with both - branches distinguish between the two. We can now purge CLAW for good! claw-playbook is Islandora Playbook. (Except the migrate tools, there is some trouble de-clawing that). There were some issues with Travis/Packagist (packagist wasn't getting redirected to the new location on Islandora... but Danny magically poked Packagist until it worked, ask him if you see this again). 
    1. Committer groups (7x, 8x) will remain distinct and will have different permissions on different branches. Islandora 8 workflow is still in the works, to be reviewed by Coordinating Cmte on Friday. Will be a little more streamlined - no 24h waiting period.  Nothing has changed for Islandora 7 stuff. 
    1. The Repo that used to be CLAW is now Islandora/documentation. The "Issues" queue on there is where our main issue queue now is. 

1. Documentation Sprint! [Blog post](https://islandora.ca/content/call-documentors-islandora-8-110). It will overlap with US Thanksgiving. Links above and on the blog post to sign up, and claim a page. New "Buddy" column - a dev who knows the system and can explain to the documenter what it does. 
    1. Danny will arrange a planning meeting to discuss additional pages.

1. CLAWDIT! almost done.
    1. Questions about whether to roll in high-demand features like breadcrumbs into Islandora core (with a toggle) vs a submodule with its own readme page. Arguments were made on both sides.

1. Issue Roundup (can we get them in the release?)
    1. Audio tn's: Homarus can now create PNG's (merged); now kayakr has an open PR. Can someone merge?
    1. Versioning: where are we at? Eli, Seth: derivatives messed up? Possibly due to the testing process? Jared will test. Is this conceptually hook_node_insert/hook_node_update the right time to set the version flag? There's a misalignment between the concepts of versions between Drupal and Fedora. Or is there? Discussion ensued. We're gonna figure out how to "line them up".
    1. FITS - needs a tester for Danny's PR. 

1. Anything else?
    1. Issue 1280: Document field types? will be included in the sprint.


