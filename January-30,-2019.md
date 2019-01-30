## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Standard Time US (UTC-5)
* Zoom link: https://zoom.us/j/203396828
* IRC:
  * Join the #islandora chat room via [Freenode Web IRC](http://webchat.freenode.net/) (enter a unique nick)
  * Or point your IRC client to #islandora on irc.freenode.net

## Attendees
- Daniel Lamb
- Melissa Anez
- Alan Stanley
- Alexander O'Neil
- Brian Mathews
- Cricket Deane
- Don Richards
- Jared Whiklo :stars:
- Jonathan Green
- Marcus Barnes
- Mark Jordan
- Minnie Rangel
- Natkeeran
- Seth Shwa
- Tunde Molnar
- Yamil Suarez

## Agenda

1. CLAW Documentation Sprint: https://docs.google.com/spreadsheets/d/1s5GCs9zrJsXevOulyRehpC-wdn4ShOVvEeaHDN_A2eo/edit#gid=464391084
    1. Sandbox is back up! http://future.islandora.ca
1. Meet your newest Social Media Influencer :rofl: https://www.youtube.com/watch?v=fEDzfSPjKEo
1. [Google Summer of Code](https://opensource.googleblog.com/2019/01/seeking-projects-for-gsoc-2019.html) - Applications due soon
1. https://github.com/Islandora-CLAW/CLAW/issues/930 (aac as default, mp3 as optional; Do we need lame or can ffmpeg with libmp3lame will do?)
1. Please review and merge https://github.com/Islandora-CLAW/controlled_access_terms/pull/18
1. Issue Roundup
    1. https://github.com/Islandora-CLAW/CLAW/issues/1014
    1. https://github.com/Islandora-CLAW/CLAW/issues/1013
1. ... (feel free to add agenda items)

## Minutes
1. Recruiting for the documentation sprint. No experience necessary. Helping others with their first experience. Sandbox is available future.islandora.ca 
1. Video of Danny running a migration and also does a customization at the end. Youtube has removed annotations, so all the links and commands are in the video description. 
1. We applied for Google Summer of Code last year, but were not successful. This is a project to get people involved with OSS projects funded by Google. We need to figure out some projects that the community needs and could get buy in for. We also need a mentor for this person and project.
    1. Jared suggests editing the RDF mapping in Drupal and that a librarian or metadata specialist would be best as a mentor, but he would certainly help. Perhaps Rosie.
1. The only audio derivatives in 7.x are MP3, should we change to AAC for CLAW. In the current (7.x) video solution pack we use AAC as the audio stream. What about WebM? Has anyone used the HTML streaming features of videojs product? No one on the call has. Consensus to start with one and expand but definitely cover AAC and MP3.
1. Nat tested this before the update hook was added. Update hooks will enable easy export of the updates to islandora_demo. Danny will test today.
1. Issue Round-up:
    1. Changes to the UrlMinter seem not to be taking effect. Jared thinks Milliner has a copy as its dependency in its `/vendor`. But there is not, so something else is happening. Danny also worried about the **default** hostname, it should the actual Drupal URI.
    1. Some way of collecting collection agreements and storing them with the data. License agreements much the same want to store it with the object it references. Just wanted to get these out for comment by the community. Perhaps using the [Workflow](https://www.drupal.org/project/workflow) module would get us a lot of the way there?
1. Questions?
    1. Committer's workflow can not be edited as is, we may need to switch back to Google docs.
    1. Will there be OAI-PMH support in the release. Probably not, but it will come shortly. It is on the roadmap for the CANARIE RDM project.
    1. Have setup a CLAW instance with Fedora 4, should they migrate to Fedora 5 or will there be any large changes in the near future?