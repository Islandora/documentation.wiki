## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Standard Time US (UTC-5)
* Zoom link: https://zoom.us/j/203396828
* IRC:
  * Join the #islandora chat room via [Freenode Web IRC](http://webchat.freenode.net/) (enter a unique nick)
  * Or point your IRC client to #islandora on irc.freenode.net

## Attendees
1. Daniel Lamb
1. Melissa Anez
1. Aaron Birkland
1. Alexander O'Neill
1. Bryan Brown
1. Don Richards
1. Jonathan Green :stars:
1. Mark Jordan
1. Natkeeran
1. Rosie LeFaive
1. Alan Stanley
1. Seth Shaw
1. Tunde Molnar

## Agenda

1. [docs spreadsheet](https://docs.google.com/spreadsheets/d/1wI_K5Y0XJSIBXoJ84VxObcy8TT07TuypIE_P3C0rnzU) for the sprint
1. [PR to fix extra / in gemini urls](https://github.com/Islandora-CLAW/islandora/pull/113)
1. [7.x Migration Metadata Preview](https://github.com/Islandora-CLAW/CLAW/issues/1021)
1. [Easy newbie ticket](https://github.com/Islandora-CLAW/CLAW/issues/1020)
1. [How best to handle long names/titles when D8 has maxlength set to 255?](https://github.com/Islandora-CLAW/CLAW/issues/1017)
1. [Audio derivatives!](https://github.com/Islandora-CLAW/CLAW/issues/930) Thanks @Natkeeran!
    1. https://github.com/Islandora-CLAW/Crayfish/pull/58
    1. https://github.com/Islandora-CLAW/islandora/pull/114
    1. https://github.com/Islandora-CLAW/islandora_demo/pull/18
1. [The long and winding saga for pdf.js that could've been avoided if Travis was provisioned with Ansible: A cautionary tale](https://github.com/Islandora-CLAW/islandora_demo/pull/16)
1. [PHP 7.1](https://github.com/Islandora-Devops/claw-playbook/pull/91)
1. ... (feel free to add agenda items)

## Minutes

1.    - **New Documentation Spreadsheet**
      - https://docs.google.com/spreadsheets/d/1wI_K5Y0XJSIBXoJ84VxObcy8TT07TuypIE_P3C0rnzU
      - Help keep people on track
      - Rosie and Danny have been working on it
      - If anyone wants to add more rows / pages / suggestions please feel free its a work in progress.
      - Documentation sprint is happening March 4th. 
      - Please sign up if you have availability and want to help!
      - https://docs.google.com/spreadsheets/d/1s5GCs9zrJsXevOulyRehpC-wdn4ShOVvEeaHDN_A2eo
1.    - **PR to fix extra / in gemini urls**
      - New PR here: https://github.com/Islandora-CLAW/islandora/pull/113
      - From Mark J
      - Maybe it would be a good thing to add some tests to
      - Events are currently tested, but we could add more there
      - Mark and Danny to talk offline about it. 
1.    - **7.x Migration Metadata Preview**
      - New ticket here: https://github.com/Islandora-CLAW/CLAW/issues/1021
      - Create a custom Migrate destination plugin that allows testing of metadata migrations
      - Would be nice to be able to have a preview. 
      - Lot of commitment as its currently written, you can roll back migrations, but it takes a lot of work to iterate like that. 
      - Make a sort of dashboard. Maybe have available through the UI. 
1.    - **Set the site name on the Vagrant to "Islandora 8"**
      - https://github.com/Islandora-CLAW/CLAW/issues/1020
      - As part of the de-clawing of Islandora, we should change the name of the vagrant site
      - Probably more things to be changed as we continue to declawify
      - Brian volunteered to help take this on. 
      - The vagrant machine name should probably change as well
      - Might be a good documentation task to grep though the code for CLAW
1.    - **How best to handle long names/titles when D8 has maxlength set to 255?**
      - https://github.com/Islandora-CLAW/CLAW/issues/1017
      - Taxonomies populated during migration cannot contain term names longer than 255 characters
      - Migrate blows up if titles are longer then 255 
      - A suggestion is to make a new long field to put in titles into, and populate the title field with a truncated field. 
      - Seth suggested a module that modifies the length of the field in core. 
      - Alexander made some suggestions about how we might architect a solution using fields rather then modifying the code Drupal tables.
1.    - **🎶 Audio derivatives**
      - https://github.com/Islandora-CLAW/CLAW/issues/930
      - Tested and working
      - Very exciting to get added in
      - May be some DRYing of the code by collapsing some code/modules together
      - One plugin that does everything for FFMPEG instead of separate for audio / video
      - If we keep it separate, there is some boilerplate, but then we get to keep two repos
      - Nat is leaning towards keeping them separate instead of collapsing them together to keep our options open with drift between audio and video in the future.
1.     - **The long and winding saga for pdf.js that could've been avoided if Travis was provisioned with Ansible: A cautionary tale**
      - https://github.com/Islandora-CLAW/islandora_demo/pull/16
      - Nat added the PDF.js viewer, another awesome contribution
      - Highlights a discrepancy between how we deploy for unit tests vs with ansible
      - would be nice to work through how we could use our ansible scripts to provision the environment we use for testing in travis
1.    - **Install PHP 7.1**
      - https://github.com/Islandora-Devops/claw-playbook/pull/91
      - Jared made PR to pull 7.1 into our playbook already