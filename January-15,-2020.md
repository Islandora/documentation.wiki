## Time/Place

This meeting is held in Zoom. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Standard Time US (UTC-5)
* Zoom link: https://zoom.us/j/203396828

## Attendees
* Alan Stanley
* Gavin Morris
* Donald Moses
* Willow Gillingham
* Danny Bernstein
* Seth Shaw
* Alex O'Neill
* Betany Seeger
* Brandon Wiegel
* Chris Kellen
* Debbie Flitner
* Cary Gordon
* Mark Jordan 🌟 
* Jared Whiklo
* Noella MacIntyre
* Tammy Wolf
* Eli Zoller



## Agenda

1. Testing Sprint
    1. [Sign up sheet](https://docs.google.com/spreadsheets/d/1s5GCs9zrJsXevOulyRehpC-wdn4ShOVvEeaHDN_A2eo/edit#gid=311132370)
    1. [Test cases](https://docs.google.com/spreadsheets/d/1K0OlrN4xE-jRKX7-zJCFhL980YjQBQZyKqqCGyScyZ8/edit)
1. Two Camps for 2020:
    1. [Fedora / Islandora Camp @ ASU](https://wiki.lyrasis.org/display/FF/2020-02+Islandora+and+Fedora+Camp+Arizona)
    1. [Islandora Camp PEI](https://islandora.ca/camps/icamppei)
1. Two upcoming webinars!
    1. [Jan 21 - Islandora 8 at UNLV](https://zoom.us/meeting/register/up0kdu2tpjwrq89OFojxpHi-DMg-qkdbOA)
    1. [Feb 4 - Paged and Complex Content in Islandora 8](https://zoom.us/meeting/register/v5YocuGvrDgrTI3XRjHyIaeV9EHQAlhlzw)
1. How to handle new complex metadata fields (ie. identifier with type or other fields requiring subfields) - Carried over from last week.
1. [Proposed Changes to Content Modeling](https://docs.google.com/document/d/14Dxzz-4U4L_ICqhZge99usp-LvhWJPFsvULp_32e7P4/edit#heading=h.aiz03qh9n0l)
1. Issue Roundup
    1. https://github.com/Islandora/documentation/issues/1395
    1. https://github.com/Islandora/documentation/issues/1396
    1. https://github.com/Islandora/documentation/issues/1398
1. _Feel free to add agenda items..._

## Notes

### Testing sprint
Sign up!

### Camps
* ASU camp is filling up quickly, so if you're interested, register soon.
* PEI is beautiful and has excellent seafood, and you can't swing a lobster without hitting an Islandora community member.

### Webinars
UNLV webinar will feature their ArchiveSpace integration, among other things.
Paged content webinar will also demo "all the new stuff". More user oriented than developer oriented.

### How to handle new complex metadata fields (ie. identifier with type or other fields requiring subfields):
There appears to be interest in how we can handle complex (with attributes, hierarchical, multipart, etc.) metadata elements. The Slack thread is the best place to chime in if you're intrested. Seth pointed out that complex fields pose some challenges for mapping to RDF and in indexing/search.

### Proposed Changes to Content Modeling

* Remove requirements on the Model field
   * Important to keep in mind that this proposal is about loosening defaults, not major structural changes to what we have now.
   * The implications of these changes need to be incorporated into our documentation. As Danny says it's a grey area that we need to make less grey.
* Loosen requirements on the External URI field
   * Not proposing to get rid of the External URI field on terms.
   * Proposing that we also support Linked Authority Link fields in the same way.
   * Some discussion of deployment workflows (dev -> staging -> prod). There are lots of resources in the Drupal world on this but we should document it in terms of how Islandora-specific defaults, etc. might be impact it and how it related to the playbook.
* Use file mime type in favor of the Display Hints field to control viewers
   * Does not preclude what people already do.
   * Rosie: "This would be a change to how Islandora Defaults makes decisions [about which viewer to use]; we are not adding or removing functionality."
   * Mark had some difficulty articulating his position (which turned out to be what Danny is proposing in the document), but everyone is used to that.
* Make Collections and Pages separate content types from Repository Item in islandora_defaults
   * Quite a bit of discussion about adding more content types, in effect multiple 'default' content models that are less bloated than Islandora Defaults and more specific to content models.
* Allow Media to Hold More than One Type of File
   * Did not get to.
* Allow Multiple Original Files for One “Item”
   * Did not get to.

### Issue roundup
   * Did not get to.

