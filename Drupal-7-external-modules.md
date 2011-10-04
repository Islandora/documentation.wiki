### Scorm no Drupal 7 port
### LDAP has a port to Drupal 7
Its not the same module but hopefully we could use it similarly to how we used the drupal 6 version.  See notes below.

i've been trying to think of modules that we rely on that may not be ported to drupal 7.  The main one would be LDAP and the LDAP integration module has not been ported to Drupal 7 but there is a new LDAP project http://drupal.org/project/ldap.  Authorization and Authentication look like they work (thats what they say below anyway).  I'm not sure if we would need the query or views etc. and not 100% sure how it would work with our stuff (I think it should be similar to the old one but until someone tests it we won't know for sure).

See #1115704: Version and Releases Status Updates for current status. Looking for mix of funding and/or developers to take tasks for a 7.x-1.0 release candidate for early December.
Chip In Page
More maintainters and documentation needed.
LDAP Authentication is feature complete, with good simpletest coverage.
LDAP Authorization is feature complete and has good simpletest coverage. Works with drupal roles and organic groups.
LDAP Query, LDAP Views, and LDAP Feeds are the data integration foundations for 7.x-1.0 module. All need additional work and simpletest coverage.
No automated migration for ldap integration Drupal 6 (ldap_auth, ldap groups, etc.)

Another one I can think of is scorm, I can find two scorm modules one is abandoned and reports 25 installs the other reports 36 installs and is still maintained but both are Drupal 6 only.

I can't really think of any others, we use imageapi and stuff like that but all the core stuff should be there although there maybe differences on how we would use them.


