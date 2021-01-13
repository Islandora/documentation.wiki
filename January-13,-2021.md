## Time/Place

This meeting is held virtually via Zoom, with an open channel for chatter on Slack. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Standard Time US (UTC-5)
* Zoom link: https://zoom.us/j/97345581392
* Join us on the Slack Islandora 8 Channel https://islandora.slack.com/archives/CM5PPAV28

## Attendees
* Danny Lamb
* Kristina Spurigin
* Willow Gillingham
* Eli Zoller
* Alexander O'Neill :star: :muscle:
* Seth Shaw
* Kyle Huynh
* Debbie Flitner
* Adam

## Agenda

1. Upcoming Open Meeting: [Jan 28th](https://docs.google.com/document/d/1IqUAxFq59HQPFjp4pAuZB80-bLqLZ2XIksopu4uzsL8/edit?usp=sharing)
1. ISLE Updates
1. Moving from Travis to Github Actions
    1. https://github.com/Islandora/islandora/pull/823
    1. https://github.com/Islandora/islandora/pull/821 ?
1. Captions
    1. https://github.com/Islandora/islandora_defaults/pull/44
1. PR Roundup
    1. https://github.com/Islandora/islandora/pull/821
    1. https://github.com/Islandora/islandora/pull/818
    1. https://github.com/Islandora/islandora_defaults/pull/43
    1. https://github.com/Islandora/islandora/pull/820
1. _Feel free to add agenda items..._

(Last 10 Minutes): Roundtable

## Notes


Call for contributions for open meeting.

### ISLE Updates

Danny says he and Nigel have been doing foundation work to get ready for an ISLE release. There is now an automated build process to create images based on commits as they come in.

### Moving from Travis to GitHub actions 

Islandora repository is now running on GitHub actions. Danny reports that it feels faster than with Travis.  Other repositories to be transitioned in near future.


    1. https://github.com/Islandora/islandora/pull/823
    1. https://github.com/Islandora/islandora/pull/821 ?

Eli suggests continuing to support Drupal 8.9.x, likely can be done but Danny not committing just yet.

### Captions

    1. https://github.com/Islandora/islandora_defaults/pull/44

The implementation that Eli did is a single field for the caption file on the audio and video media types. Seth raised issue of multiple caption files for multiple languages.

Modelling this is an open question.

Seth says simple solution is to make the fields repeatable.

There isn't much activity in the wider Drupal world around supporting translated field files.

Rosie raises point that we would not want to force a site to be milt-language site-wide to just support multiple language captions in a media file.

Related issue: https://www.drupal.org/project/drupal/issues/3056714. Updated October 2019.

Discussion of whether to move forward with the PR as-is. How long do we want to wait for the Drupal patch?

Rosie offers reminder of users who will have lots of data that we should consider not being too disruptive towards.

This patch is slated for Drupal 9.2, expected release date June 16, 2021.

Seth suggests porting the patch to Islandora namespace and swap later.

Decision to test the patch and push to give it more attention, but plan for handling if it doesn't get merged as well.


### PR Roundup

https://github.com/Islandora/islandora/pull/821
:Closed 


https://github.com/Islandora/islandora/pull/818
:Seth will test but it's pending on the playbook's Drupal 9 branch needing to be fixed.

:PHPUnit testing not working in Playbook. Danny suggests making a separate issue for this.

https://github.com/Islandora/islandora_defaults/pull/43

https://github.com/Islandora/islandora/pull/820
:Agreed to merge.





### Roundtable


Discussion of creating a separate content type vs. Customizing Defaults.

Willow: Happy 1 year work-a-versary

Alexander: Noticed that migrate_7x_claw needs some updates, will work on a patch.

Seth: Doing a performance evaluation, currently working on a plan.

