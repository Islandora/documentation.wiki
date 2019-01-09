## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Standard Time US (UTC-5)
* Zoom link: https://zoom.us/j/203396828
* IRC:
  * Join the #islandora chat room via [Freenode Web IRC](http://webchat.freenode.net/) (enter a unique nick)
  * Or point your IRC client to #islandora on irc.freenode.net

## Attendees
* Danny Lamb
* Melissa Anez
* Rosie Le Faive ✨ 
* Jared Whiklo
* Mike Bolam
* Seth Shaw
* Don Richards


## Agenda

1. Re-published documentation: https://islandora-claw.github.io/CLAW/
1. Formalizing the Committer's Workflow: https://drive.google.com/file/d/1tq55NWIZrqvUrgmBXHEUt0__cCPfn6_r/view?usp=sharing
1. Video derivatives are ready to test: https://github.com/Islandora-Devops/claw-playbook/pull/89
1. [Islandoracon Workshops](https://docs.google.com/document/d/1FgGH0VVJ2FaensG470fy8mxga8K6DVKJCEkC6vRR9cU/edit) again. Closing soon (end of week). Add more CLAW? Vote for CLAW! CLAW CLAW!
1. Issue Roundup
    1. https://github.com/Islandora-CLAW/CLAW/issues/994
    1. https://github.com/Islandora-CLAW/CLAW/issues/995
    1. https://github.com/Islandora-CLAW/CLAW/issues/998
    1. https://github.com/Islandora-CLAW/CLAW/issues/999
    1. https://github.com/Islandora-CLAW/CLAW/issues/1000

1. ... (feel free to add agenda items)

## Minutes

1. Re-published documentation: https://islandora-claw.github.io/CLAW/
   1. Docs got republished! For the first time in a while! It was a little sticky; we need to fix some bugs in the "deployment" process. 
   1.  Upcoming sprint will be an excuse for auditing documentation (like for 7x releases) - be prepared for an announcement.
   1. Lots of changes upcoming, including structural. 
1. Formalizing the Committer's Workflow: https://drive.google.com/file/d/1tq55NWIZrqvUrgmBXHEUt0__cCPfn6_r/view?usp=sharing
   1. Danny is requesting feedback. You should be able to open it in StackEdit and comment.
1. Video derivatives are ready to test: https://github.com/Islandora-Devops/claw-playbook/pull/89
   1. advanced OSGI stuff, deployed in Ansible. Try that PR, blow out your roles/external, and vagrant up. Now if you want to make a new derivative
        * make a microservice
        * configure it in Drupal to pump out the derivative message
        * add a couple variables to your ansible inventory (thanks to this playbook)
    1. Had to make some config changes in islandora_demo (now that we're using Original File not Preservation Master)
    1. There's an issue in F5, there's a weird error half of the time where it repeatedly fails before finally generating the derivative. Be warned. I
    1. It currently basically copies - makes an MP4 without scaling/etc. Are there more sensible defaults for this? (when uploading a Drupal Video, it has to be an MP4. though you could upload other types but they would have to be "File"s not "Video"s. 
    1. Transcripts? Don will discuss later
    1. Thanks to Jared an Nat for help wrestling the OSGI bear.
1. [Islandoracon Workshops](https://docs.google.com/document/d/1FgGH0VVJ2FaensG470fy8mxga8K6DVKJCEkC6vRR9cU/edit) again. Closing soon (end of week). Add more CLAW? Vote for CLAW! CLAW CLAW!
    1. Add some workshops!! We'd like it balanced with more CLAW. These are the 90-min workshops which get set up in different tracks.
    1. When this is available for voting, please go vote! 
    1. CLAW! CLAW! CLAW! 
1. Documentation of Migrate CLAW CSV has been updated and moved from dannylamb's repo to Islandora! 
    1. https://github.com/Islandora-CLAW/migrate_islandora_csv
1. Issue Roundup
    1. https://github.com/Islandora-CLAW/CLAW/issues/994
        1. This is discussing technical metadata for layout and text objects, like hOCR. 
        1. We have enough infrastructure to create OCR derivatives (we just haven't set up any yet)
        1. We want to ask OP for more details about what this "toolset" should include - e.g. editing? (probably out of scope), ability to select the text in the image viewer? added value OCR (e.g. full TEI with links, URI's, and the ability to display cool stuff based on those URI's...)? export epub or html based on this kind of input? Ascii art?
    1. https://github.com/Islandora-CLAW/CLAW/issues/995
         1. we'll update to match the new EDTF spec, see https://www.loc.gov/standards/datetime/edtf.html for an outline of differences.
    1. https://github.com/Islandora-CLAW/CLAW/issues/998
         1. It makes a formal data type out of an "EDTF string" (even though it's just a wrapper around a string). PR is there for testing: https://github.com/Islandora-CLAW/controlled_access_terms/pull/18 
         1. There will be a follow-up PR on islandora_demo.
         1. before release, we'll consider renaming islandora_demo into islandora_defaults (and maybe controlled_access_terms?)
    1. https://github.com/Islandora-CLAW/CLAW/issues/999
         1. didn't get to it
    1. https://github.com/Islandora-CLAW/CLAW/issues/1000
         1. didn't get to it

