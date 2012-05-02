## Updates
Paul has been working to keep things close together. Book solution pack is Alan's from his github, book viewer is a combination of everybody's work. Paul's been trying to add things - search, configuration for DSID, relationship to book object, and other stuff. Solr module is a dependency. Jason's changes have been merged. The only real difference between Jason's and ours is that we still do book metadata, not page metadata, but Paul things that he can make things work. 

Global namespace suggestion of Jonathan's has been used. Page relationship <issequencenumber> has replaced <ispagenumber>. 

### Action Items
* Links instead of tabs? - put out to google dev list (Alan)
* Solr dependency for book solution pack (Committers Meeting - David and Alan)
* Create the ability to change weights and labels for tabs in the interface in a configuration panel in book solution pack (Paul)

Digital Humanities Module 
* Regular tab labels and just define a new tab called critical editing. 


* Basic Book Solution Pack vs Advanced Book Solution Pack/Digital Humanities Modules
** Relevant datastreams and functions
** backward compatibility

* Alan's work relies on the current release of the solution pack. Digital Humanities Module is currently two modules (cwrc and shared canvas) will be amalgamated. 

Basic Solution Pack
Users upload images that are OCRd by Tesseract and presented in the IA viewer. Internal services are turned off for miscroservices.
Digital Humanities Module adds CWRC/Shared Canvas Integration to any image based solution pack (Books, Simple Image, Large Image)


* JIRA ticket #577 (Abbyy datastreams. Datastream names)
* namespace resolution for relationships - what relationships are we using? 
* Internet Archives Viewer
* Page Management stuff that Alan's done 
* Release schedule and tasks.