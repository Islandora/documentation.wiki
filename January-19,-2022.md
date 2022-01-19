## Time/Place

This meeting is held virtually via Zoom, with an open channel for chatter on Slack. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Time US (UTC-5)
* Zoom link: https://zoom.us/j/97345581392
* Join us on the Slack Islandora Channel https://islandora.slack.com/archives/CM5PPAV28

## Attendees
* Nat, Alan, Adam, Alex, Don (Chair), Jordan, Kristina, Kyle, Melissa, Seth, Isabella (notes)

## Agenda

1. [Issue Roundup - Link sorted by date](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora+user%3AIslandora-Devops)
1. [PR Roundup- Link sorted by date](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora+user%3AIslandora-Devops+is%3Apr+draft%3Afalse)
1. Media/Node relationship (Nat)
1. Feel free to add more, or add something from [Islandora Discussions](https://github.com/Islandora/documentation/discussions)


## Minutes

* Alex is looking to address the following bug https://github.com/Islandora/documentation/issues/2034 , with the caveat that the change can be made configurable
* Seth to follow up with Jared for further details on testing in order to review https://github.com/Islandora/islandora/pull/861
* Seth to review and test https://github.com/Islandora/controlled_access_terms/pull/77
* Awaiting Rosie's feedback to address moving facets to the header https://github.com/Islandora-Devops/islandora_install_profile_demo/pull/6
* Don wrote a BASH script to catch the error represented in this ticket https://github.com/Islandora-Devops/isle-dc/pull/213 and Kristina identified cases where a search for the error may not be caught. Ultimately the bug can be addressed by disabling then re-enabling views, reinstalling Islandora.
* Nat facilitated discussion about the current [media/node relationship in Islandora](https://docs.google.com/document/d/11PBwZgWNpN4eiUhrt1y9fxO0RBPdQ6tnSWnv-Q2mm8A/edit#heading=h.ygg3237qo8rv). Currently, media points to a node, which is not normally how Drupal works. Non-Drupal behavior creates technical debt, and if this is addressed with major refactoring, a greater amount of onboarding and learning resources as well as capabilities out of the box (ex. webform) would be available to users. Seth brought up that multifile media does have issues with metadata support.