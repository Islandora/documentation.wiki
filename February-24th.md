# Roadmap Meeting February 24th

## Time and Place

DGI, 1:30 - 3:30 Friday February 24th

## Agenda

* Update from Jonathan
  * Current Work
     * Jonathan distributed a link to documents: design for the repository API. He is currently looking at having a release next week, which would be a low-level version, including a number of specific tests.
     * An example of a test is to test the XML coming back from Fedora so we can determine if it is a version we support.
     * Jonathan also had some ideas regarding security: Drupal could point to Fedora, but otherwise Fedora would be inaccessible to the outside world unless a hole is available through the firewall.
  * Plans 
* Securing Druapl 7
  * Remove the servelet filter, authenticate through drupal
  * Fix up the servelet filter code
  * Solr Authentication
  * Audit stream
* Update on drupal solr views
