## Time/Place

This meeting is held virtually via Zoom, with an open channel for chatter on Slack. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Time US (UTC-5)
* Zoom link: https://zoom.us/j/97345581392
* Join us on the Slack Islandora Channel https://islandora.slack.com/archives/CM5PPAV28

## Chair Roster

These are the core members of TAG and will take on chair of the meeting if there are no volunteers, and will support volunteers who are chairing for the first time: 

* Don 
* Jared 🪑
* Seth
* Rosie
* Willow

## Attendees
* Alan, Kirsta, Don, Jared (Chair), Adam, Alan, Alex, Jordan, Kyle, Nat, Rosie, Yamil, Isabella (notes)

## Agenda

Note that links are to the document repository only. New issues in other repositories or organizations will not appear in this list, and should be added by interested parties directly to the agenda.

1. [Issue Roundup - Link sorted by date](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+user%3AIslandora+user%3AIslandora-Devops)
1. [PR Roundup- Link sorted by date](https://github.com/pulls?q=is%3Aopen+archived%3Afalse+user%3AIslandora+user%3AIslandora-Devops+is%3Apr+draft%3Afalse)
1. Kirsta: Islandora 7 box hosted at UPEI (sandbox.islandora.ca) <-- move to deprecate unless folks feel we really need it and can devote time to migration into DigitalOcean.
1. Feel free to add more, or add something from [Islandora Discussions](https://github.com/Islandora/documentation/discussions)


## Minutes
* Issue of taking JSON-LD out of context https://github.com/Islandora/documentation/issues/2034 Discussion around context and configurability - there may be few people who use these alter hooks, so further configurability options may not be the solution. Maybe `make user` can alter hook for consistency. Alex will follow up and create a PR to address.
* https://github.com/Islandora-Devops/isle-dc/pull/213 Fixes error affecting the loading and viewing of node pages. Nat will review and test.
* https://github.com/Islandora-Devops/isle-dc/pull/214 Quick fix to address PDF.js library not downloading, not necessarily a long-term solution but it addresses the problem. Nat will review and test this PR as well.
* The above issue raised a conversation around what the `make local` should do/what belongs in `make local` vs. elsewhere. Rosie will create a new Islandora discussion to ask about use cases and scenarios people need, and cross-post to the ISLE slack.
* https://github.com/Islandora/documentation/pull/2002 This PR helps people create their own homepage, there are testing instructions provided. Alex will review and test.
* The Islandora 7 Legacy sandbox will be taken down. The sandbox URL should then resolve to test.islandora.ca
* There is a wildcard cert being used both for Islandora and the sandbox, and certificate expiration is an issue. [Certbot](https://certbot.eff.org/) automates certificate renewal. There is possible [DigitalOcean integration](https://www.digitalocean.com/community/tutorials/how-to-create-let-s-encrypt-wildcard-certificates-with-certbot). Need to explore how ISLE and Certbot can be made to work together to renew the certificate automatically.