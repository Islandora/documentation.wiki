## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Daylight Time US (UTC-4)
* Dial-in Number: (641) 715-3570
  * Participant Code: 304589#
  * International numbers: [[Conference Call Information]]
  * Web Access: https://www.freeconferencecallhd.com/wp-content/themes/responsive/flashphone/flash-phone.php
* IRC:
  * Join the #islandora chat room via [Freenode Web IRC](http://webchat.freenode.net/) (enter a unique nick)
  * Or point your IRC client to #islandora on irc.freenode.net

## Attendees
- Daniel Lamb
- Marcus Barnes
- Bryan Brown
- Natkeeran
- Jared Whiklo
- Jonathan Green

## Agenda

1. Depreciate Islandora-CLAW/claw-vagrant, Islandora-CLAW/drupal-project
1. Good to merge? 
    1. https://github.com/Islandora-CLAW/islandora/pull/71
    1. https://github.com/Islandora-Devops/claw-playbook/pull/40
1. Next CENTOS obstacle: https://github.com/Islandora-Devops/claw-playbook/pull/51
1. Recent Issues:
    1. https://github.com/Islandora-CLAW/CLAW/issues/780
    1. https://github.com/Islandora-CLAW/CLAW/issues/781
    1. https://github.com/Islandora-CLAW/CLAW/issues/784
    1. https://github.com/Islandora-CLAW/CLAW/issues/785
    1. https://github.com/Islandora-CLAW/CLAW/issues/787
    1. https://github.com/Islandora-CLAW/CLAW/issues/788
1. ... (feel free to add agenda items)

## Minutes
### Depreciate Islandora-CLAW/claw-vagrant, Islandora-CLAW/drupal-project
* Danny - Need the Islandora-CLAW/drupal-project to specify the drupal version. We have to clean up and move it to head, then only specify the drupal version.
* Jonathangee - geerlingguy seems receptive to PRs. We can submit the request.  
* Danny - We can ask geerlingguy to see how we can pin down a version.
* Danny  - Islandora-CLAW/claw-vagrant has been deprecated.
* Natkeeran - CLAW README needs to be updated.

### Good to merge?
* https://github.com/Islandora-CLAW/islandora/pull/71 and https://github.com/Islandora-Devops/claw-playbook/pull/40 can be merged.  

### CENTOS obstacle: https://github.com/Islandora-Devops/claw-playbook/pull/51
* Jared - Common defaults can be shared for Debian and CENTOS.  However, in this case the timezone need to be set per installation.  Perhaps, this can moved to all.yml.

### Recent Issues
* Deleting files in Drupal - https://github.com/Islandora-CLAW/CLAW/issues/780 - Seems like Drupal does not provide a way to delete files in the core.  Though there are modules, it would be cleaner to provider our own.
* When Deleting the Media and delete the corresponding file - https://github.com/Islandora-CLAW/CLAW/issues/781.  This should be provided as option to the users.
* drush version issues - https://github.com/Islandora-CLAW/CLAW/issues/784 - 
    * Jared - Not as straight forwarded as initially thought.  Further looking into this one.  
* pdf content type - https://github.com/Islandora-CLAW/CLAW/issues/785
    * Bryan Brown - Are there any documentation about RDF mapping 
    * Natkeeran  - https://github.com/Islandora-CLAW/CLAW/blob/master/docs/islandora/rdf-mapping.md
    * Bryan Brown - Does Drupal respect RDF restrictions?
    * Danny - No, Drupal does not directly work with ontology.  It simply maps the content of Drupal fields to RDF.  Only if you do the mapping, it will be populated into Fedora and Triplestore.  
    * Bryan Brown - Looking to create a standard ETD (thesis) metadata application profile for IR.  
* Updating media file - https://github.com/Islandora-CLAW/CLAW/issues/787 - 
    * Danny - Some tools provide default header for Content Type.  We should reject these. Maybe, we can get this list from some Drupal configuration.
* Memory not sufficient - https://github.com/Islandora-CLAW/CLAW/issues/788
    * Danny - vagrant requirement needs to be updated. Documentation should be upfront about the memory requirements.  

### Other 
* Media Entity version
    * Natkeeran - Can we update the Media Entity module version (https://www.drupal.org/project/media_entity) as some of the media entities need 2.x version.
    * Danny - Yes, I don't see any major issues with that.
* TN and WebImage uses Image vs JP2 and TIFF uses File
    * Danny - This is due to this issue. https://www.drupal.org/project/drupal/issues/101. It seems that this has been addressed in Drupal 8.5. We should be able to use image once we move to Drupal 8.5.
* Book content type
    * Natkeeran - Has anyone explored Book entity/bundle provided by Core.
    * Danny - I have explored to some extent. It uses a unique entity. It may not meet all our use cases such as Newspapers ans Serials. However, we can 





