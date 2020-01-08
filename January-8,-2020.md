## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Standard Time US (UTC-5)
* Zoom link: https://zoom.us/j/203396828
* Join us on the Slack Islandora 8 Channel https://islandora.slack.com/archives/CM5PPAV28

## Attendees

* Daniel Lamb
* Melissa Anez
* Alexander O'Neill
* Cary Gordon
* Chris Kellen
* Danny Bernstein :stars:
* Eli Zoller
* Gavin Morris
* Noah Smith
* Jared Whiklo
* Mark Jordan
* Natkeeran Kanthan
* Rosie LeFaive
* Alan Stanley


## Agenda

1. [Fedora / Islandora Camp @ ASU](https://wiki.lyrasis.org/display/FF/2020-02+Islandora+and+Fedora+Camp+Arizona)
1. Two upcoming webinars!
    1. [Jan 21 - Islandora 8 at UNLV](https://zoom.us/meeting/register/up0kdu2tpjwrq89OFojxpHi-DMg-qkdbOA)
    1. [Feb 4 - Paged and Complex Content in Islandora 8](https://zoom.us/meeting/register/v5YocuGvrDgrTI3XRjHyIaeV9EHQAlhlzw)
1. [ISLE 8 Service Mapping](https://docs.google.com/spreadsheets/d/1nucm-6jdasdpOlAaNSx8oSzNPxSncmwl4fDoM78hMLo/edit)
1. Danny Bernstein's PRs to decouple the database
    1. https://github.com/Islandora-Devops/ansible-role-crayfish/pull/31
    1. https://github.com/Islandora-Devops/ansible-role-matomo/pull/6
    1. https://github.com/Islandora-Devops/ansible-role-fcrepo/pull/9
1. Last pieces of the FITS puzzle?
    1. https://github.com/Islandora-Devops/islandora-playbook/pull/129
    1. https://github.com/Islandora-Devops/ansible-role-alpaca/pull/8
1. [Stale version of islandora on install?](https://github.com/Islandora-Devops/islandora-playbook/pull/148)
1. How to handle new complex metadata fields (ie. identifier with type or other fields requiring subfields)
1. _Feel free to add agenda items_

## Notes
* Come to the Fedora/Islandora Camp at ASU!  Feb 24-26
* Webinars!  Come:
   * Seth Shaw will head up the UNLV Jan 21st call
   * Danny Lamb will host Paged and Complex Content on Feb 4th
* Isle 8 Service Mapping
   * Planning process is happening now
   * Gavin Morris has made a list of services and containers
   * 2pm Eastern call tomorrow (Thursday)
   * What’s missing? Come help them
   * Docker encourages one service per container
   * Aiming for out of the box support for enterprise level islandora8
   * Not sure if base platform (Ubuntu vs Centos) will be standardized or not
   * Firewall configuration will likely be external but folks can expect clear documentation on ports
* Danny Bernstein’s PRs to decouple the database
  * We need people to test this PRs
* Last pieces the FITS puzzle
     *  One possible improvement - specify fits fields that you want to extract for indexing in SOLR
     *  We need people to sign-off on them and/or merge them.
     *  Gavin is wondering about scripts baked into ansible roles and possible implications on a Dockerized services
