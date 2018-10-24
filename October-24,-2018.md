## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Daylight Time US (UTC-4)
* Zoom link: https://zoom.us/j/203396828
* IRC:
  * Join the #islandora chat room via [Freenode Web IRC](http://webchat.freenode.net/) (enter a unique nick)
  * Or point your IRC client to #islandora on irc.freenode.net

## Attendees
- Daniel Lamb
- Melissa Anez
- Alan Stanley
- Bethany Seeger
- Bryan Brown
- Jared Whiklo
- Jonathan Green
- Marcus Barnes
- Mark Jordan :stars:
- Minnie Rangel
- Paul Clifford
- Paul Pound
- Seth Shaw
- Yamil Suarez

## Agenda


1. Recommendations for testing (with eye on moving to production)
    1. Install on Vagrant VM or native OS? (keeping future updates in mind)
    1. Is Ubuntu 16.04 best choice for native OS? Does it matter?  
    1. How to open up on the network (not just localhost)?
1. Travis is back :tada:?  
1. Merged PRs
    1. https://github.com/Islandora-Devops/ansible-role-matomo/pull/1
    1. https://github.com/Islandora-Devops/claw-playbook/pull/80
1. https://github.com/Islandora-CLAW/CLAW/issues/888: test with https://github.com/Islandora-Devops/claw-playbook/pull/79
    1. https://github.com/Islandora-CLAW/islandora/pull/102
    1. https://github.com/Islandora-CLAW/controlled_access_terms/pull/9
    1. https://github.com/Islandora-CLAW/islandora_demo/pull/4
1. ... (feel free to add agenda items)

## Minutes

15 people on today's call... big crowd.

1. Recommendations for testing (with eye on moving to production)
    1. Install on Vagrant VM or native OS? (keeping future updates in mind)
       * Danny has deployed via Ansible on Digital Ocean. Instructions are in the claw-playbook README.md. Seth says he has also used ansible outside of the vagrant to create a new VM. He also says that ansible handles updates well.
    1. Is Ubuntu 16.04 best choice for native OS? Does it matter?  
       * 18.04 should work out of the box.
    1. How to open up on the network (not just localhost)?
       * Trusted host settings need to contain an IP address and a domain. Also, ports for http, etc. must also be opened in firewall configs, etc.
1. Travis is back
    * Migration from github.org to github.com is done. Still need some PRs under #905 to complete the cleanup. One implication of the new setup is that we are limited to 2 simultaneous builds. To get unlimited, we'd need to pay for a $1550 US/year subscription to Travis. Melissa suggested that we get a sponsor for it.
1. Merged PRs
    1. https://github.com/Islandora-Devops/ansible-role-matomo/pull/1 - thanks @seth-shaw-unlv!
    1. https://github.com/Islandora-Devops/claw-playbook/pull/80 - thanks @ppound!
1. https://github.com/Islandora-CLAW/CLAW/issues/888: test with https://github.com/Islandora-Devops/claw-playbook/pull/79
    1. https://github.com/Islandora-CLAW/islandora/pull/102
    1. https://github.com/Islandora-CLAW/controlled_access_terms/pull/9
    1. https://github.com/Islandora-CLAW/islandora_demo/pull/4
    * Danny will do some cleanup on the outstanding dependent PRs, and @seth-shaw-unlv will merge.
    * He will also open a PR for his work in https://github.com/dannylamb/migrate_7x_claw/tree/linked-agents
    * Bethany asked about what comes over in this new migration, in particular how it works if you don't have access to Fedora. Lots of options, since Drupal 8 migrate source plugins are pretty flexible. Danny says that what he's got in the above branch illustrates a bunch of different approaches.