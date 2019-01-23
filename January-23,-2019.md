## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Standard Time US (UTC-5)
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
- Cricket Deane
- Don Richards
- Jared Whiklo
- Jonathan Green
- Marcus Barnes
- Mark Jordan
- Minnie Rangel
- Natkeeran Kanthan
- Seth Shaw

## Agenda

1. https://islandora.ca/content/release-kraken
    1. <img src="https://i.imgur.com/7drHiqr.gif"/>
1. [Travis-CI acquired by Idera](https://blog.travis-ci.com/2019-01-23-travis-ci-joins-idera-inc)
1. [PDF Viewer!](https://github.com/Islandora-Devops/claw-playbook/pull/90) (thanks @Natkeeran!) 
1. Issue Roundup
    1. https://github.com/Islandora-CLAW/CLAW/issues/1006
    1. https://github.com/Islandora-CLAW/CLAW/issues/1007
    1. https://github.com/Islandora-CLAW/CLAW/issues/1008
    1. https://github.com/Islandora-CLAW/CLAW/issues/1009
    1. https://github.com/Islandora-CLAW/CLAW/issues/1011

1. ... (feel free to add agenda items)

## Minutes
1. [CLAW Release](https://islandora.ca/content/release-kraken) and Call to Action announcement.  [Documentation sprint signup](https://docs.google.com/spreadsheets/d/1s5GCs9zrJsXevOulyRehpC-wdn4ShOVvEeaHDN_A2eo/edit#gid=464391084).  No prior experience with CLAW or programming experience is required.  After this sprint, we will have a testing sprint.  

   * Mark Jordan - How do we document and inform the differences between Islandora 8 vs Islandora 7.  How explicit this information need to be presented in the Islandora 8 documentation?
   * Danny - Have to balance the documentation between targeting greenfield and 7.x audience?
   * Mark Jordan - Need to provide as much support as possible to make the transition from 7.x to 8.x.  Need the community input regarding this.  
   * Jared - It is important, but keep we need to keep the documentation separate.  The main difference is the object model.  
   * Danny - We will write the Islandora 8 documentation describing the features and how/to for Islandora 8.  We will provide separate supplementary documentation for 7.x comparison and migration info.  

2. [Travis-CI acquired by Idera](https://blog.travis-ci.com/2019-01-23-travis-ci-joins-idera-inc)

   * Jonathan Green - Have some concerns about the private equity company that acquired it.  May have to consider other CI options, i.e Circle CI.  

3. [PDF Viewer!](https://github.com/Islandora-Devops/claw-playbook/pull/90) 

   * DonRichards - Need to generate derivatives related to PDF such as TN, pdf/a, [pdf/ua](https://www.loc.gov/preservation/digital/formats/fdd/fdd000350.shtml), ocr etc.  

   * Danny - If we find the tooling needed to generate these derivatives, we can include that in the derivative creation framework.

   * Jared - [pandoc](https://github.com/jgm/pandoc/issues/3215#issuecomment-386866301) is a possible tool to generate the pdf/ua.

4. Issue Roundup

* typed string - https://github.com/Islandora-CLAW/CLAW/issues/1006: 
   * Seth - Creating new field types complicates search.  Recommends implementing this feature with a widget.

* claw-playbook should use PHP 7.1 - https://github.com/Islandora-CLAW/CLAW/issues/1007
   * Danny - We need to move it to 7.1.  Though, our tests are run against 7.1, the installation is still using 7.0.  We also should move it to Ubuntu 18.

* Unable to uninstall controlled_access_terms - https://github.com/Islandora-CLAW/CLAW/issues/1008
   * Seth - This is a feature in the core, where it does not allow fields to be easily removed.  There is no programmatic way to handle this.  This is a documentation issue.  

* Upgrade Process - https://github.com/Islandora-CLAW/CLAW/issues/1011
   * Danny - We will discuss this in detail in the next meeting.