## Time/Place

This meeting is held virtually via Zoom, with an open channel for chatter on Slack. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Standard Time US (UTC-5)
* Zoom link: https://zoom.us/j/97345581392
* Join us on the Slack Islandora 8 Channel https://islandora.slack.com/archives/CM5PPAV28

## Attendees
* Danny Lamb
* Melissa Anez
* Jordan Dukart
* Eli Zoller
* Seth Shaw
* Alexander O'Neill
* Mark Jordan
* Daniel Aitken
* Nat Kanthan :star: :muscle: 
* Gavin Morris
* Don Richards
* Adam Vessey
* Kristina Spurgin
* Jared Whiklo
* Kyle Huynh


## Agenda

1. Sprint Update
    1. Dropping support for PHP 7.2 and adding support for 7.3
    1. Dropping support for versions of drupal 8.7 and under (due to context definitions)?
1. Adding version at the tops of readmes
1. Issue Roundup
    1. https://github.com/Islandora/documentation/issues/1738
1. PR Roundup
    1. https://github.com/Islandora/islandora/pull/812
    1. https://github.com/Islandora/Crayfish/pull/85
    1. https://github.com/Islandora/chullo/pull/77/files
    1. https://github.com/Islandora/islandora_usage_stats/pull/71
    1. https://github.com/Islandora/islandora_ontology/pull/18
    1. 
1. _Feel free to add agenda items..._

## Minutes
1. Drupal 9 Sprint Update
    * Islandora 8/9 will support php 7.3 and php 7.4, will no longer support 7.2 or lower versions.
    * Only Drupal 8.8+ version will be supported.
    * Composer 2.0^ is needed
    * Drupal project is no longer needed.  Now, we are using Drupal recommended project, and we can specify the Drupal version we are specifying.  
    * An update process needs to be defined.
    * ISLE and Ansible releases are coming soon.

2. Adding version at the tops of readmes
    * Islandora Modules should indicate the required dependencies in the READMEs, specially the required Islandora version.

3. Issue Roundup
    * https://github.com/Islandora/documentation/issues/1738 - Need a way to find Islandora 8 sites in the wild.  Perhaps, we can add it to the path, or find an opt-in way to announce an islandora instance.  Path Alias maybe a way to append islandora to path.  Another option is to include a powered by Islandora status page with some useful information.  Example: https://ladi.lib.utexas.edu/en/about.  We should be cautious with respect to baking in things that can be perceived as telemetry.  

     * There seems to be consensus that including a useful islandora info/status basic page as the least intrusive option to help discover Islandora 8 instances in the wild.  Of course, the users can choose to delete that page.  

4. PR Roundup
    * https://github.com/Islandora/islandora/pull/812
    * https://github.com/Islandora/Crayfish/pull/85 - Which branch should build status point to? We should make it easier for people with the least information. We will put the status on the main branch.  
    1. https://github.com/Islandora/chullo/pull/77/files - Unused import statements should trigger coding standards.
    1. https://github.com/Islandora/islandora_usage_stats/pull/71

5. Islandora Open Meeting update
    * Nice demos by Mark Jordan, Eli and others.
    * Good engagement from the community.
    * EDTF related issue needs to be ticketed.



