# Roadmap Meeting - June 8, 2012 - post-sprint
Present: Mark, Jonathan, Paul, Donald
Absent: Kirsta

## Islandora Drupal6 

### Release Schedule
* code freeze on Monday aft - June 11th
* DGI bugfix day this friday - June 8th
* Release candidate on Tuesday - June 12th
* Full release next Tuesday - June 19th

### Contents of D6 release
* Book SP
** Everything appears to be working ... is a combination of the various booksp in dev's repos
*** Paul needs to check it in to the D6x branch
** uses post release islandora
** integrates both IIV and IABook Viewer
*** switchable with supports for both bookCModel and IAbookCModel
*** IIV war needs to be rebuilt and deployed
** uses new rels
*** update script is required
**** drush script and module is available (drush preferred as updates can be lengthy)
** new feature - highlight the terms after search

* OAI module ... J will package for release
** includes validation for OAI_DC
** David to prepare documentation

Additional fixes to: 
* Core, Batch, Collection, Harvester, Solr, Audio, Book, Basic Image, Large Image, PDF, Video, and Forms



## Islandora Drupal 7 - beta release - Tuesday June 12th or 19th?
* to do - update existing sandbox site to include d7
** Paul to discuss approaches with Peter
*** both d6 and d7 sandbox instances will point to the same Fedora.
* known issue with COLLECTION_POLICY DS ... the collection_policy.xsd will need to be updated. (eg. remove <searchTerms>)
* Modules getting released include: Core, Collection Mgr, Solr, Forms, Basic Image
* a new theme (Kris)
* to do - Jason to determine where tuque will reside. 
* Paul is working on a d7 version of the bookSP ... for a future release.

## General Discussion
* PDF solution pack ... 
** to do: create Flexpaper ticket in Jira and attach code (dm)
* Large Image Viewer ... what are the options - IIP, Diva-js, Seadragon, LoC, panojs
** JP2000 issues ... dependencies, poor tools for manipulating JP2000, licensing, current sdep/sdef method for calling IIV is difficult to change/troubleshoot for the inexperienced.



