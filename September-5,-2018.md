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
- Bethany Seeger
- Marcus Barnes
- Mark Jordan :stars:
- Minnie Rangel
- Natkeeran
- Paul Clifford
- Rosie LeFaive
- Seth Shaw
- Yamil Suarez

## Agenda

1. Migration sprint debrief
1. Next steps?
    1. https://github.com/Islandora-CLAW/CLAW/issues/916
    1. https://github.com/Islandora-CLAW/CLAW/issues/917
    1. https://github.com/Islandora-CLAW/CLAW/issues/908
        1. https://github.com/Islandora-CLAW/islandora/pull/97
    1. https://github.com/Islandora-CLAW/controlled_access_terms/pull/8
1. Some UX improvements
    1. https://github.com/Islandora-CLAW/CLAW/issues/909
    1. https://github.com/Islandora-CLAW/CLAW/issues/919
1. Minnie's spotlight
1. Any more questions re: https://groups.google.com/forum/#!topic/islandora/urzXEpRDQWw ?
1. ... (feel free to add agenda items)

## Minutes

1. Migration sprint debrief: Outcome of sprint was very good. https://islandora.ca/content/7x-claw-migration-sprint-complete is a good summary. The main module used in migrations is https://github.com/Islandora-Devops/migrate_7x_claw (thanks @whikloj!). Running the source 7.x and the target CLAW on the same host will be a lot slower than running the two sites on separate physical hosts. Call out to the Metadata IG for work on Openrefine, mappings, and use cases. https://github.com/lsulibraries/xml2csv also very useful (@carakey++). Also shout out to @seth-shaw-unlv for https://github.com/Islandora-CLAW/controlled_access_terms. Question about focus for next sprint; unknown at the moment, but options probably will come out of recommendations from the TAG, with discussion from the community.
1. Next steps?
    1. https://github.com/Islandora-CLAW/CLAW/issues/916 - adding an `alter` seems like a good aproach so other modules can modify the mappings if it needs to. @seth-shaw-unlv provides http://178.128.224.245/node/1?_format=jsonld as an example of what a module might alter. Some discussion, with general approval. @nat asked how we're handling the RDF mapping of compound fields. @seth says in some cases those fields will be flattened, but this is standard Drupal behavior. We need to figure out how to do this so that the compound-ness is not lost, probably via an `alter`. Related: https://github.com/Islandora-CLAW/CLAW/issues/889.
    1. https://github.com/Islandora-CLAW/CLAW/issues/917 - see issue.
    1. https://github.com/Islandora-CLAW/CLAW/issues/908 - see issue.
        1. https://github.com/Islandora-CLAW/islandora/pull/97
    1. https://github.com/Islandora-CLAW/controlled_access_terms/pull/8 - @Natkeeran will help test; also @seth-shaw-unlv will open a new PR to include a demo metadata profile.
1. Some UX improvements
    1. https://github.com/Islandora-CLAW/CLAW/issues/909: Some discussion of how to handle this. Perhaps add an option to delete "children" in the existing confirm form?
    1. https://github.com/Islandora-CLAW/CLAW/issues/919 - see issue. Probably doesn't need a solution as complex as the current multistep forms, something simpler will likely do.
1. Minnie's spotlight: They are ingesting books. Has modifed https://github.com/mjordan/claw_rest_ingester to allow her to ingest books. Is using the Drupal book module, and modifies the relevant database tables directly. Will demo/show and tell in a future CLAW call.
1. Any more questions re: https://groups.google.com/forum/#!topic/islandora/urzXEpRDQWw ?