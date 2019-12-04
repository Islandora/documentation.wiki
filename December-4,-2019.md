## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 1:00pm Eastern Daylight Time US (UTC-4)
* Zoom link: https://zoom.us/j/203396828
* IRC:
  * Join the #islandora chat room via [Freenode Web IRC](http://webchat.freenode.net/) (enter a unique nick)
  * Or point your IRC client to #islandora on irc.freenode.net

## Attendees
- Daniel Lamb
- Melissa Anez
- Aaron Birkland
- Alan Stanley
- Alex O'Neill
- Brandon Weigel
- Cary Gordon
- Chris Kellen
- Danny Bernstein
- Eli Zoller
- Natkeeran Kanthan :stars:
- Rosie Le Faive
- Willow Gillingham
- Yamil Suarez
- Jared Whiklo
- Seth Shaw

## Agenda

1. Documentation repo auto-deploying to github Pages
1. [Proposed Content Modeling Changes Document](https://docs.google.com/document/d/14Dxzz-4U4L_ICqhZge99usp-LvhWJPFsvULp_32e7P4/edit?usp=sharing)
1. Issue Roundup
    1. https://github.com/Islandora/documentation/issues/1359
    1. https://github.com/Islandora/documentation/issues/1360
    1. https://github.com/Islandora/documentation/issues/1361
    1. https://github.com/Islandora/documentation/issues/1364
    1. https://github.com/Islandora/documentation/issues/1366
    1. https://github.com/Islandora/documentation/issues/1367
    1. https://github.com/Islandora/documentation/issues/1369
    1. https://github.com/Islandora/documentation/issues/1372
    1. https://github.com/Islandora/documentation/issues/1373
    1. https://github.com/Islandora/documentation/issues/1374
    1. https://github.com/Islandora/documentation/issues/1379


## Minutes
### Documentation Sprint work is compiled and up!

### [Proposed Content Modeling Changes Document](https://docs.google.com/document/d/14Dxzz-4U4L_ICqhZge99usp-LvhWJPFsvULp_32e7P4/edit?usp=sharing)

The above noted document proposes significant changes or extensions to how content is modelled in Islandora 8.  Currently each resource is modelled as one node (or more nodes as in the case of book) that has multiple media and each media will have one file.  All derivatives are separate media.  In fedora the non-binary/file resource will point to the media fields for the file's descriptive metadata. 

The proposal is to allow for one media to contain multiple files.  Files will be additional fields on the media.  All files will point to the same fcr:metadata in fedora.  This supports the use case where the additional file representations are needed, but they don't need to be separate media with metadata.  One of the motivation is to avoid clutter in the media listing.   

Danny proposed that the media can know about the files via predicates top down, which we seem to avoid due to some RDF best practices!  Making use of Blazegraph for this type bi directional inferencing was also discussed.

It is proposed as an extension and not a replacement to the current model.  It will serve the use case where additional files are need to be attached to media, where that file's metadata is of less importance such as thumbnails or 
transcripts.  

It was discussed that the above proposed change should work with the Flysystem or storage configuration setup.

Rosie pointed out that additional metadata can be supplied to the files in a single media via additional fields, and that metadata will be synched to fedora.  

Jared emphasized the need to set clear defaults with respect to modelling and behaviour as most people will change them.  

Mark Jordan pointed that the use case where FITs info is needed for Preservation Master file as well as Original file.  In that case, Seth recommended that they be separate media.

Danny noted that this extension will be useful addition as long as it does not break any backward compatibility.  

