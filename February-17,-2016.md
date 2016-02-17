## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Daylight Time US (UTC-4)
* Dial-in Number: (641) 715-3570
  * Participant Code: 304589#
  * International numbers: [[Conference Call Information]]
  * Web Access: https://www.freeconferencecallhd.com/wp-content/themes/responsive/flashphone/flash-phone.php
* IRC:
  * Join the #islandora chat room via [Freenode Web IRC](http://webchat.freenode.net/) (enter a unique nick)
  * Or point your IRC client to #islandora on irc.freenode.net

## Attendees
* Ed Fujikawa
* Nigel Banks
* Diego Pino Navarro
* Melissa Anez :joy_cat:
* Danny Lamb
* Jared Whiklo :pencil2: :sparkles: 

## Agenda

1. Islandora namespace abbreviation
 * PREFIX claw: <https://wherever/models#> ??
 * ..others ??
2. Project Plan / Services Document
 * What are something discreet pieces of code we'd like to work on
3. Sprint updates
 * link rel="" for indirect containers definition.
4. CLAW Lessons (updates)
5. ... (anything you want to add!)

## Minutes

1. No strong opinions for anything. 

    **Danny** likes **isl** cause its short and we may have to type it alot.

    **Jared** likes **claw** because claw == CLAW.

    Consensus is **isl**

2. Project Plan has not had many changes.

    **Danny** has not had much time to work on his new Services document.
    
    For the time being we can go back to this [Services document](https://docs.google.com/document/d/1zLeLf4V1pDOGrsMK5uqWAUCwd408nhML5fnjK7_Ti5E/edit?usp=sharing) and consider each service as a discreet piece of work. 

    It needs to be cleaned up for insertion into the Project plan. As well as inserting the bigger tasks (sync collision resolution). **Danny** to write up a blurb about solving the replication problem to use for garnering funds.

3. Good start to the sprint, **Danny** hoping to wrap his first bit of work today/tomorrow. 

    **Diego** wants to know what we should use for the relation, in the Link header. As the "/members/" child of a collection is only used to add new proxies to the parent collection. 

    **Diego** suggests _create-form_ as it is a "form to create a resource".

    **Danny** suggests _index_ as it could refer to the aggregate forms of the resources. 

    We can stick with _member_ for now. **Diego** has a [pull request](https://github.com/Islandora-CLAW/CLAW/pull/152) for now, we can pull against the pull. 

    **Nigel**'s Docker work is fairly polished except for Karaf, which is giving him some problems when not run as *root*. Cool stuff that has come out of this effort, drush make commands, etc.

4. Claw lessons - http://islandora.ca/content/islandora-claw-lessons-sign-form

    First lessons are filling up :+1: 

    Lesson plan is to show the core community how we are working, what Fedora 4 is and how they can get involved.

    Getting them up-to-date on how Fedora 4 works (XML to RDF), how our current (7.x-2.x) CLAW works, how Sync Gateway works, how Camel works, and how to add a new content-type. Lastly how our current microservices framework is being built.

    Good opportunity to get feedback from the community on what our new Islandora should be.

5. [**Diego**'s "crazy" idea](https://docs.google.com/document/d/1wUgmUzVEj61JAmOflxKA9w9bh8VxSt_pZBR5yznqwgU/edit#), if you have some time to read it.

    Idea is to have your data model built on top of ontologies which are resources inside your repository. Being able to extend and create new data models without creating new hard-coded data models.

    (_this blurb was written by Jared and may not reflect any form of reality as presented in the the attached paper_)

6. **Danny** wrote up a short blurb in the project plan around _Improved Sync_, copied here for visibility:

    The current sync machinery will inevitably yield inconsistencies under heavy load. We need a better technique to synchronize data between Fedora and Drupal that retains the ability to interact with either Fedora or Drupal whilst maintaining data integrity.  Currently, ideas are leaning towards [Lamport Timestamps](https://en.wikipedia.org/wiki/Lamport_timestamps) or [Version Vectors](https://en.wikipedia.org/wiki/Version_vector) in order to identify conflicts between concurrent interactions, with conflict resolution handled under a simple rule such as “Fedora always wins”.


