## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Standard Time US (UTC-5)
* Zoom link: https://zoom.us/j/203396828
* IRC:
  * Join the #islandora chat room via [Freenode Web IRC](http://webchat.freenode.net/) (enter a unique nick)
  * Or point your IRC client to #islandora on irc.freenode.net

## Attendees
- Danny Lamb
- Melissa Anez
- heeeeeeeeere's rosie
- Jared Whiklo :stars:
- Marcus Barnes
- Mark Jordan 
- Paul Clifford
- Paul Pound
- Seth Shaw

## Agenda

1. 🦃 🦃 🦃 🐫 
1. Issue Roundup
    1. [Testing Fcrepo 5](https://github.com/Islandora-CLAW/CLAW/issues/966)
        1. [Using Standard JWT Claims](https://github.com/Islandora-CLAW/CLAW/issues/736): https://github.com/Islandora-CLAW/islandora/pull/84
    1. [First scaling issue](https://github.com/Islandora-CLAW/CLAW/issues/978)
    1. [Tomcat8 role doesn't work with tags](https://github.com/Islandora-CLAW/CLAW/issues/979)
    1. [ml/JsonLD doesn't support PHP 7.2](https://github.com/Islandora-CLAW/CLAW/issues/960)
        1. https://github.com/lanthaler/JsonLD/pull/92 got merged!
        1. Can be resolved with https://github.com/Islandora-CLAW/chullo/pull/73
    1. Giving up on https://github.com/Islandora-CLAW/CLAW/issues/957 for a bit
    1. https://github.com/Islandora-CLAW/CLAW/issues/919 would be an easy way to make a great contribution
1. ... (feel free to add agenda items)

## Minutes
1. Seth's in-laws have a nice computer.
1. Issues.
   1. Fedora 5's Shiro scheme uses a servlet filter so moving our Syn from a Valve to a Filter.
       * Need a new release of Syn cut.
       * Then Mark will re-test.
       * Then we need to provide some reasonable default permissions on Fedora to allow syncing.
   1. Migration works, metadata works fine. But when the media was migrated on a smaller set it was fine, but on 1700 images some database conflict messages were showing up. Too many files open, trying to allocate the same node id to more than one resource.
       * First we need a configurable way to throttle derivative creation, probably limiting activemq clients.
       * Could also be a problem with the REST interface in Drupal which might be why it was trying to allocate the same node id more than once.
   1. Jared should be able to get this cleaned up with a small PR.
   1. ml/JsonLD have updated to support PHP 7.2 🥂, need to update Chullo PR. Jared to update the `composer.lock` file.
   1. Danny having some problems, but has it somewhat working.
      * This allows us to define new Alpaca connectors very easily by just providing configuration. It is possible from OSGI but is hard to understand how to do it. [fcrepo-camel-toolbox](https://github.com/fcrepo4-exts/fcrepo-camel-toolbox) is doing this, so we need to figure out how to do in Gradle what they are doing with Maven. 
      * Work at https://github.com/dannylamb/Alpaca/tree/refactor-blueprint
   1. Shorten and make easier the object creation workflow through the UI. Would be nice to have a block that allows you to upload a file and add the type of file, etc so it could be embedded in the current form.