## Time/Place

This meeting is held virtually via Zoom, with an open channel for chatter on Slack. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Standard Time US (UTC-5)
* Zoom link: https://zoom.us/j/97345581392
* Join us on the Slack Islandora 8 Channel https://islandora.slack.com/archives/CM5PPAV28

## Attendees

* Danny Lamb
* Melissa Anez
* Debbie Flitner :star: :muscle: 
* Alan Stanley
* Seth Shaw
* Eli Zoller
* Jordan Dukart
* Natkeeran
* Alexander O'Neill
* Mark Jordan
* Elliot Metsger
* Willow Gillingham
* Rosie Le Faive
* Adam Vessey
* Nguyen Huynh
* Bethany Seeger
* Jonathan Green


## Agenda

1. Survey results soon to be published
1. Master -> Main rename bungling
1. Issue Roundup
    1. [JSON-LD does not invalidate cache effectively.](https://github.com/Islandora/documentation/issues/1605)
    1. [Test needed in JsonldTypeAlterReaction for using taxonomy term](https://github.com/Islandora/documentation/issues/1606)
    1. ["Mirador" tag is added independently of Islandora Mirador being enabled](https://github.com/Islandora/documentation/issues/1608)
    1. [Extracted Text Media Type missing a few fields?](https://github.com/Islandora/documentation/issues/1609)
    1. ["isNewVersion" is in the wrong spot in event messages](https://github.com/Islandora/documentation/issues/1610)
1. Open PRs
    1. _Please add any PRs you'd like to get addressed_
1. _Feel free to add agenda items..._

## Minutes

1. Survey results soon to be published
    1. Danny is working on this. The results will be an article on islandora.ca, linking to a Google sheet of results without identifying info.
1. Master -> Main rename bungling
    1. Danny used a find/replace script and needs to fix a few issues. Please be patient, this is still in flux. 
    1. PRs went against master instead of dev, some URLs are messed up.
    1. Default branches need to be changed to dev.
    1. Give Danny a heads-up if you notice other problems.
1. Jordan Dukart is our newest committer. Yay Jordan! \o/
1. Issue Roundup
    1. [JSON-LD does not invalidate cache effectively.](https://github.com/Islandora/documentation/issues/1605)
        1. No work on this yet, please take a look.
    1. [Test needed in JsonldTypeAlterReaction for using taxonomy term](https://github.com/Islandora/documentation/issues/1606)
        1. Code is running in defaults but we need functional tests written for this.
        1. Will also make an issue for documentation of basics of writing tests.
    1. ["Mirador" tag is added independently of Islandora Mirador being enabled](https://github.com/Islandora/documentation/issues/1608)
        1. Islandora Defaults adds tags for other viewers but some of those are included in the module so that’s ok. Code that involves viewers with separate modules should check to make sure the module is enabled before doing anything.
        1. Adding migration of terms in install seems like the way to go, so that it runs when the module is enabled and you can control the order of when things happen.
        1. PR already available, take a look.
    1. [Extracted Text Media Type missing a few fields?](https://github.com/Islandora/documentation/issues/1609)
        1. This type doesn’t have the same fields, including access terms, that other media types have. 
        1. Because it was intended to only be a derivative, never an Original File.
        1. However if someone provides their own OCR, even as a derivative, it should have access terms and other base file metadata to be consistent with other media types.
        1. Additional note: Access controls will need to be more thoroughly handled in the future.
    1. ["isNewVersion" is in the wrong spot in event messages](https://github.com/Islandora/documentation/issues/1610)
        1. This doesn’t really affect anything but we are not compliant with standards.
1. Open PRs (my Zoom restarted and I had choppy internet for the rest of the meeting so I missed some discussion at various points in this section -dlf)
    1. Mirador block - Eli will fix. Also something about phpcbf.
    1. [PR to change documentation to point to the correct branch URL](https://github.com/Islandora/documentation/pull/1607).
        1. Someone please run mkdocs on this.
    1. [PR clarifying documentation on the playbook](https://github.com/Islandora/documentation/pull/1598) 
        1. Can rebase this if needed, or can cherry-pick commits
    1. There will be a Doodle poll to set up a special topic meeting to discuss how to make changes from Islandora Defaults. 
        1. A short meeting happened already. [Discussion and notes from that meeting](https://docs.google.com/document/d/1T-m10EERGvJNHME_J_iC_zPWeFQL2u1uK5JuH8Vikds/edit).
    1. ISLE issues - it’s functional and usable but isn’t a finished product yet. More discussion needed about where we take this going forward.
        1. Request for documentation on how to test PRs in Docker/ISLE
        1. There is also ongoing discussion in the ISLE Slack channels