## Updates
Paul has been working to keep things close together. Book solution pack is Alan's from his github, book viewer is a combination of everybody's work. Paul's been trying to add things - search, configuration for DSID, relationship to book object, and other stuff. Solr module is a dependency. Jason's changes have been merged. The only real difference between Jason's and ours is that we still do book metadata, not page metadata, but Paul things that he can make things work. 

Global namespace suggestion of Jonathan's has been used. Page relationship <issequencenumber> has replaced <ispagenumber>. 

* Upgrade path for all people using book solution pack. Jason has a script, and Alan has a module. Alan's module can be modified to provide an upgrade path. Script so that we don't have time out issues (not GUI based). 

* All people who want to use the book solution pack from this point forward must upgrade to provide page numbers in relsext. Provide a default setting for the viewer, and make this configurable at the book level. 

* Make iiv page aware, and provide configurable viewers
* New Book Content model requires page numbers 
* One book solution pack with two bookCModels and shared PageCModel - CModel chosen on ingest and defines the viewer that the book will show in (either IAViewer or iiv). Names will be IABookCmodel and BookCModel.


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