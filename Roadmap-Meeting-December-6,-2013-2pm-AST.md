# Old Business
Attendees Mark L, Donald M., Paul P., Melissa A., Jonathan G., David W., Nick Ruest

Missing Greg C., and Kirsta S.

* Islandora Camp Updates:
     * CA Camp
       * David, Melissa - Admin track
       * Nigel and Mark Jordan - developer track
       * 10 Registered right now
       * no tshirt design yet
     * UK Camp April 2014
       * looking at April for camp in London (Kings College)
       * Admin track - Nick Ruest (could be dev as well), Donald Moses? 
       * Dev track - Alan Stanley, ?
       * Melissa can't go to London
     * GTA Camp July 2014
       * July at UofT Scarbough
       * Kirsta, Nick and Melissa to meet to discuss further

     * Possibly a camp in Colorado in the Fall (Oct. 2014)
     * Possibly one in Boston winter 2014

* W3C Standards and Islandora - possible integration and support
 * started as email discussion between Mark L. and Martin Dow (Media Mixer)
 * Standards for video
   * including chunking and annotation

* CLAs
     * Review Islandora Foundation cCLA: https://docs.google.com/document/d/1E0lWterqhTUtn_8kXmt4MXJ9tpyuhdTYsG8vSDE9Qzc
       * Nick, Mark, Melissa, Donald, Paul, Jonathan and David all +1
       * Melissa will send message to missing users for their vote.  If anyone is -1 we will update this page. 
     * Nick's progress through the ASLP
       * Nick, Mark, Melissa, Donald, Paul, Jonathan and David all +1
       * Melissa will send message to missing users for their vote.  If anyone is -1 we will update this page. 
       * Upon acceptance code will be forked into the Islandora organization's repo. 
        * Jonathan will be the one to fork the code.
     * Other things that should be brought through? XML_Sitemaps, contributions from Mark Jordan, others?
       * Nick has some work regarding checksums to go through process.
       * Mark Jordan has a baggit module (export only right now) that we could also put through the process.  Before submission Mark J. will solicit feedback from the community (for features like ingest), if feature list grows may look at crowd funding.
     * How do we add committers to Islandora? (is there a formal process) will discuss at next committers call

* Resources page
     * Published on the website: http://islandora.ca/resources
      * Not publicized yet.  Melissa is looking for review and feedback before we publicize it.
     * Will add existing devs to solution packs as component managers where it makes sense

# New Business

* Requests from the Board:
     * What's a good maximum membership for the Roadmap Committee?
      * for further discussion, initial thoughts are we don't want too large of a group
     * Is membership limited to a certain amount of time?
     * How do we determine membership?
      * needs more discussion   
     * How to determine Chair?
      * Rotating chair and note takers.
     * Timeline for Releases:
       * two a year possibly Feb. Or March then another 6 months later
          * Islandora 7.x-1.3
           * will try for Feb. release (possibly code freeze in Jan.)
          * Islandora/Fedora 4 Alpha
           * Nigel has done some documentation regarding content modules.  https://wiki.duraspace.org/display/FF/Converting+an+Fedora+3+Islandora+Content+model+to+Fedora+4+by+Example
           * Nigel also has some patches to allow Islandora to work with Fedora 4 or Fedora 3.  This currently mostly works.
* Internet Archive books and the book solution pack
 * Peter M. has done pull request regarding some of this.  Was discussed in committers call (support for other file types)
* Ongoing issues with LOC xsl not handling dates properly.
     * There are fixes - roll them in and be forked from LOC, or stick with LOC? LOC has not been responsive about fixing things on their end.
      * Donald received a message from LOC saying they would look into it, LOC Dev said if we had certain attributes set their current xslt should work.  
      * Nick knows a guy who knows a guy and maybe able to get the LOC xslt patched.
      * We could include an alternate version of the stylesheet as an option with documentation on how to use it and why you would want to use it.
