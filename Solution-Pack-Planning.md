Solution Pack	Newspapers (Enhanced)
Description	Two content models, issue and page, provide the structure around which the solution pack is built. Functionality includes the ingest of TIFF images which are automatically transformed into the image derivatives needed for preservation and display, the metadata in MODS format, and the management of the object and its datastream. A viewer is included that provides a paged interface, zoom capability, highlight of search terms on page image and user annotation. The OCR'd content is fully indexed and searchable through a Solr search interface.  Faceted browsing/filtering is also an option. 
Dependencies	newspapers:pageCModel
newspapers:issueCModel
Content Models	 
Service Definition Objects	ilives:viewerSdef
ilives:jp2Sdef
Service Deployment Objects	ilives:jp2sdep-pageCModel
newspapers:viewerSdep-pageCModel
newspapers:viewerSdep-issueCModel
Collection Objects	newspapers:collection
Sample Data Objects	newspaper issue data object
guardian:18901217000s-004

newspaper page data objects
guardian:18901217-00s-004-001
guardian:18901217-00s-004-002
guardian:18901217-00s-004-003
guardian:18901217-00s-004-004
.inc file	plugins/Newspaper.inc
 	islandora_newspaper.module
 	islandora_newspaper.install - responsible for putting in the above objects
Tasks	add ingest form/upload/add pages to content model
 	package newspaper solution pack into a Drupal module
 	incorporate student work re: image highlight/annotation (april 2011)
 	integrate MODS Editor into content models
 	implement hook to auto-install all necessary Fedora objects
 	document IIViewer ( see: http://support.vre.upei.ca/documents/160 )


Solution Pack	Book (Enhanced)
Description	The book solution pack is structured around the pageCModel, and the bookCModel. Functionality includes the ingest of TIFF images which are automatically transformed into the image derivatives needed for preservation and display, the metadata in MODS format, and the management of the object and its datastream. A viewer is included that provides a paged interface, and zoom capability. The OCR'd content is fully indexed and searchable through a Solr search interface.  Faceted browsing and filtering is fully integrated and configurable. 
Dependencies	ilives_bookCModel
ilives_pageCModel
Content Models	 
Service Definition Objects	ilives:viewerSdef
ilives:jp2Sdef
Service Deployment Objects	ilives:jp2sdep-pageCModel
newspapers:viewerSdep-pageCModel
newspapers:viewerSdep-issueCModel
Collection Objects	newspapers:collection
Sample Data Objects	Book object
ilives:112483

Page object
ilives:112483-p_028
ilives:112483-p_029 
Modules and inc files	ilives.module
 	ilive_solr_config
 	book.inc
 	ilives.install - responsible for putting in the above objects
Tasks	add ingest form/upload/add pages to content model
 	package book solution pack into a Drupal module
 	package solr configuration for books into Drupal module
 	update install file to conform with new standards
 	integrate MODS Editor into content models
 	document IIViewer ( see: http://support.vre.upei.ca/documents/160 )
	 
Note:	all references to 'ilives' to be changed to 'islandoraBook'
	page objects are tied to book objects by rels-ext, as well as PID naming convention



Solution Pack	Image Collection (Enhanced)
Description	The large image content model provides the structure around which the solution pack is built. Functionality includes the ingest of TIFF images which are automatically transformed into the image derivatives needed for preservation and display, the option to record metadata in DC or MODS format, and the management of the object and its datastream. It includes the ability to create sub-collections. A viewer is included that provides zoom capability, image rotation, and user annotation. The MODS metadata is fully indexed and searchable through a Solr search interface.  Faceted browsing/filtering is also an option. 
Dependencies	Fedora
Drupal
Islandora Core
Islandora Drupal Filter
Solr
Djatoka/Kakadu (or some other TIFF > JP2 conversion tool)
IIViewer
MODS Editor
Fedora Basket??
Content Models	islandora:slideCModel
islandora:mapCModel
islandora:imageEnhancedCModel*
islandora:collectionCModel
Service Definition Objects	ilives:viewerSdef
ilives:jp2Sdef
islandora:mods2htmlSdep
Service Deployment Objects	ilives:jp2sdep-slideCModel
islandora:mods2htmlSdep
Collection Objects	islandora:largeimages
imageEnhanced:collection*
imageEnhanced:subcollection*
Sample Data Objects	http://www.islandimagined.ca/fedora/repository/imagined:208435
http://test.islandlives.ca/fedora/repository/islandora:3/-/School%20Photo
.inc file	plugins/slide_viewer.inc
plugins/map_viewer.inc
 	 
Tasks	create a generic islandora:imageEnhancedCModel to replace the current map and slide CModels
 	create/copy the islandora:largeimages collection object as imageEnhanced:collection and create another called imageEnhanced:subcollection
 	add rotation capability to IIViewer ( http://support.vre.upei.ca/issues/1618 )
 	package Image Collection (Enhanced) solution pack into a Drupal module
 	incorporate student work re: image annotation (april 2011) ?
 	integrate MODS Editor into content models
 	document IIViewer ( see: http://support.vre.upei.ca/documents/160 )


Solution Pack	Image Collection (Basic)
Description	This solution pack provides a basic browser viewable (jpg, png, gif) image collection. Functionality includes the ingest of multiple image formats (JPG, PNG, GIF) which are automatically thumbnailed as part of the ingest process. Metadata is recorded in the DC format and the interface provides for the management of the object and its datastream. It includes the ability to create sub-collections. The DC metadata is fully indexed and searchable through a Solr search interface.  Faceted browsing/filtering is also an option. 
Dependencies	Fedora
Drupal
Islandora Core
Islandora Drupal Filter
Solr
ImageMagick
Content Models	demo:DualResImage
demo:DualResImageCollection
Service Definition Objects	demo:DualResolution
Service Deployment Objects	demo:DualResImageImpl
Collection Objects	demo:SmileyStuff
Sample Data Objects	we need a collection of jpgs
.inc file	plugins/ShowDemoStreamsInFieldSets.php
plugins/ImageManipulation.php
 	 
Tasks	use the demo Smiley Stuff collection to create a default jpg image collection
 	update the demo:DualResImage/ISLANDORACM ... to use the standard .inc method
 	package Image Collection (Basic) solution pack into a Drupal module
Solution Pack Details
Solution Pack	Institutional Repository Solution Pack
Description	The IR Solution Pack provides for the bulk ingest of RefWorks records, which are then processed 
Dependencies	Fedora
Drupal
Solr
Islandora Core Module
Islandora Drupal Filter
Islandora Solr Module
Islandora Scholar Module
JQuery Tabs Module (Drupal)
Apache Solr PHP Client 
UPEI Robertson Library javascript Rule Engine
Headless Open Office
JodConverter (http://artofsolving.com/op)
Ghostscript
Content Models	islandora:refworksCModel
Service Definition Objects	?
Service Deployment Objects	?
Collection Objects	ir:collection
Sample Data Objects	 
.inc file	plugins/ShowStreamsInFieldSets.php
plugins/Refworks.php
 	 
Tasks	integrate Islandora Solr Search module
 	enable display/export of data based on citation format desired
 	rss feed of citatioins
 	display Romeo block only when presented with a Journal ... otherwise hide
 	migrate from fieldsets to tabs??
 	migrate to MODS or some other 'vanilla' format
 	 


Solution Pack	Biological Specimen Collection
Description	This image based solution pack focuses on providing a DAMS for biological specimens. Functionality includes the ingest of TIFF images which are automatically transformed into the image derivatives needed for preservation and display, the ability to record metadata in the DarwinCore format, and the management of the object and its datastream. It includes the ability to create sub-collections. A viewer is included that provides zoom capability, image rotation, and user annotation. The DarwinCore metadata is fully indexed and searchable through a Solr search interface and results can be filtered based on facets from the metadata.
Dependencies	Fedora
Drupal
Islandora Core
Islandora Drupal Filter
Solr
Djatoka/Kakadu (or some other TIFF > JP2 conversion tool)
IIViewer
MODS Editor
Content Models	islandora:herbCModel
islandora:collectionCModel
Service Definition Objects	ilives:viewerSdef
ilives:jp2Sdef
islandora:mods2htmlSdep
Service Deployment Objects	ilives:jp2sdep-slideCModel
islandora:mods2htmlSdep
Collection Objects	herbarium:collection
Sample Data Objects	http://vre2.upei.ca/herbarium/fedora/repository/herbarium:01806
http://vre2.upei.ca/herbarium/fedora/repository/herbarium:01236
.inc file	plugins/herbarium.inc
plugins/DarwinCore.inc
xsl/specdwc.xsl
 	 
Tasks	create a generic islandora:bioCModel to replace the current islandora:herbCModel ?
 	fix date issues with current DarwinCore editing form
 	add rotation capability to IIViewer ( http://support.vre.upei.ca/issues/1618 )
 	package Biological Specimen Collection solution pack into a Drupal module
 	incorporate student work re: image annotation (april 2011) ?
 	using the MODS Editor as a starting point, create a DarwinCore metadata editor
 	document IIViewer ( see: http://support.vre.upei.ca/documents/160 )








