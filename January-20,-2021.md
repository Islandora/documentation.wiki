## Time/Place

This meeting is held virtually via Zoom, with an open channel for chatter on Slack. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Standard Time US (UTC-5)
* Zoom link: https://zoom.us/j/97345581392
* Join us on the Slack Islandora 8 Channel https://islandora.slack.com/archives/CM5PPAV28

## Attendees
* Daniel Lamb
* Melissa Anez
* Jordan Dukart
* Eli Zoller
* Rosie Le Faive
* Adam Vessey
* Seth Shaw
* Alexander O'Neill
* Nat Kanthan
* Bryan Brown
* Jared Whiklo :star: :muscle: 


## Agenda

1. Islandora Open Meeting - Jan 28th
1. Updating to Fcrepo 6
1. Issue Roundup - No new issues
    1. _Feel free to add an issue you would like to discuss_
1. PR Roundup
    1. _Feel free to add a pull request you would like to discuss_
1. Captions test update?

(Last 10 Minutes): Roundtable

## Notes
1. Meeting from 10am-2pm ET. Demo by Born Digital for work they have completed.
1. Problems all stemming from needing Java 11. In ISLE land make a separate box for the Java 11 stuff. Danny needs this somewhat working by the end of the week.
1. n/a
1. n/a
1. Captions test update, see issue https://github.com/Islandora/documentation/issues/1003. 
    
    Applied patch, get a new field type called Media Track (sp?). 
    
    Little bit of funkiness, patch did not have the correct template for Bartik. Eli fixed that and then tried adding a node and media. 

    If you add the captions to the original file, it is not displayed as the Service file is the one being displayed. So you need to wait and add it to that file, or add it to both.

    Patch uses the Drupal languages for multi-lingual support which may not be a good solution, but is what they've done.

    This is a patch of Drupal core, which is not moving or getting much attention. Do we write separate code and then hope this gets into Drupal core? Seth doesn't think there would be to many conflicts if written correctly, Danny notes that machine names need to be unique (ie. changed from the original).

   Eli is going to re-roll the Drupal patch with fixes for the Bartik theme and hopefully that will get some attention/action from the Drupal community. In the interim he will document how he patched Drupal to get captions if someone is so inclined.

Roundtable:
- Eli is having a problem where Modeshape is storing items in memory when retrieving from S3, this is causing crashes on large files. Jared suggested that the Modeshape community might have a fix.
