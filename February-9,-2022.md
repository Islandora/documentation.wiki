## Time/Place

This meeting is held virtually via Zoom, with an open channel for chatter on Slack. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Time US (UTC-5)
* Zoom link: https://zoom.us/j/97345581392
* Join us on the Slack Islandora Channel https://islandora.slack.com/archives/CM5PPAV28

## Chair Roster

These are the core members of TAG and will take on chair of the meeting if there are no volunteers, and will support volunteers who are chairing for the first time: 

* Don 
* Jared
* Seth
* Rosie🪑
* Willow

## Attendees
* Rosie (Chair), Don, Kirsta, Kristina, Alan, Alex, Melissa, Adam, Jared, Nat, Yamil, Kyle, Isabella (notes)

## Agenda

Note that links are to the document repository only. New issues in other repositories or organizations will not appear in this list, and should be added by interested parties directly to the agenda.

1. CI broken, bandaid available: https://github.com/Islandora/islandora_ci/pull/9
1. [Issue Roundup - Link sorted by date](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora+user%3AIslandora-Devops)
1. [PR Roundup- Link sorted by date](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora+user%3AIslandora-Devops+is%3Apr+draft%3Afalse)
1. Feel free to add more, or add something from [Islandora Discussions](https://github.com/Islandora/documentation/discussions)
1. Kirsta: What is left here to do, and plausible to do before August? https://github.com/Islandora/documentation/wiki/Proposed-Technical-Roadmap. I have been taking notes about things people have been talking about doing here: https://docs.google.com/document/d/16uYNdfAmhxfxw5tU12UfZLmRn3_NNFEQRemcgLhhHG8/edit#


## Minutes

* https://github.com/Islandora/islandora_ci/pull/9 This is blocking several other PRs. There was an update to PHP coder standards and paths have changed. This is a bandaid solution and there may be a more robust approach with specifications like "any version greater than", "any version less than". This PR is merged and closed.
* https://github.com/Islandora-Devops/isle-buildkit/issues/186 A PR has been drafted to address this issue, Kristina to review.
* https://github.com/Islandora-Devops/isle-buildkit/issues/184 This issue may require further discussion (github discussion)? Need further understanding of how this work would be resourced - is ISLE group still operating?
* https://github.com/Islandora-Devops/isle-dc/issues/221 This refactoring change would improve organization. It could affect dependencies so this needs to be checked and tested.
* https://github.com/Islandora/documentation/issues/2046 Kristina created an "orphan media view" - all those without nodes can be displayed for cleanup. Kristina will create a PR to address the issue.
* https://github.com/Islandora/documentation/issues/2045 Another improvement for media view usability from Kristina, she will create a corresponding PR.
* https://github.com/Islandora/documentation/issues/2047 Might be a UI visibility issue, Alex to take this on.
* https://github.com/Islandora/documentation/issues/2043 Discussion around this issue raised the idea of "purge object" as another explicit action.
* https://github.com/Islandora/documentation/issues/2042 Rosie to take this on.
* Additional architecture discussion from Alex: Proposed solution for extracting Fitz data is a post save hook