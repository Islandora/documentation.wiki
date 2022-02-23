## Time/Place

This meeting is held virtually via Zoom, with an open channel for chatter on Slack. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Time US (UTC-5)
* Zoom link: https://zoom.us/j/97345581392
* Join us on the Slack Islandora Channel https://islandora.slack.com/archives/CM5PPAV28

## Chair Roster

These are the core members of TAG and will take on chair of the meeting if there are no volunteers, and will support volunteers who are chairing for the first time: 

* Don 
* Jared🪑
* Seth
* Rosie
* Willow

## Attendees
* Jared Whiklo (Chair)
* Don Richards
* Alan Stanley
* Willow Gillingham
* Rosie Le Faive
* Yamil Suarez
* Adam Vessey
* Alexander O'Neill
* Melissa Anez
* Kristina Spurgin
* Kyle Huynh
* Isabella Nikolaidis (notes)

## Agenda

Note that links are to the document repository only. New issues in other repositories or organizations will not appear in this list, and should be added by interested parties directly to the agenda.

1. [Issue Roundup - Link sorted by date](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora+user%3AIslandora-Devops)
1. [PR Roundup- Link sorted by date](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora+user%3AIslandora-Devops+is%3Apr+draft%3Afalse)
1. Feel free to add more, or add something from [Islandora Discussions](https://github.com/Islandora/documentation/discussions)
1. Changes to [Isle-dc's Wiki](https://github.com/Islandora-Devops/isle-dc/wiki)
1. From Kirsta: Note that these meeting notes will move in the next couple of weeks! When we make the switch to the new Wiki, we'll send Google messages out and Slack messages out. 
1. From last week: Can we talk about what Islandora Defaults would morph into in an ideal world? (Added by Kirsta) https://github.com/Islandora/documentation/discussions/2023 


## Minutes
* https://github.com/Islandora-Devops/islandora-sandbox/issues/8 There is a module PDF.JS and a library PDF.JS. Don investigated and it looks like the library is missing, and adding the library to the composer file may fix this. Added to Willow's queue.
* https://github.com/Islandora/controlled_access_terms/pull/78 The constraint affects things going in via the forms and also in migration. Wider than widget configuration. Need some EDTF knowledge to test - Rosie will take a look at testing.
* https://github.com/Islandora/islandora_defaults/pull/64 This takes out requirements for some odd access terms which were taken out before, but didn't get erased from this submodule. This PR targets the Mirador code. Jared to test.
* https://github.com/Islandora/documentation/discussions/2049 Don welcoming feedback on this approach to create a install profile for IR that is a branch of the current install profile. Blocker is feedback needed for the install profile PR.
  * Alan created a skeleton IR for one of his clients - one of the issues he ran into was there is an ISLE install - cannot put LDAP in 
if you do a new fresh build with a new container. IR is gonna need LDAP - it's in the buildkit but not showing up. LDAP module requires PHP's LDAP. This needs to be added to the buildkit but appears not to propagate through, though there have been fresh builds since then. Alan will post in the slack channel, but it's a blocker currently. With Docker, lack of flexibility can be an issue.
* https://github.com/Islandora-Devops/isle-dc/wiki Don created an ISLE DC wiki to organize information on ISLE DC - need to make sure this information is easily accessible from the new community wiki.