By Alan Stanley - Sept 25, 2012

## Using the Tuque API to build and manipulate Fedora Repository objects.

### To build a new object:

Create array of ContentModels for the object.  This will normally be a single element array:

'$content_models = array(array('pid' => 'islandora:collectionCModel'));

Identify the namespace for the new pid, and identify the collection the object is to be a member of.

$namespace = 'islandora';
$collection_pid = 'islandora:root';

Create the object using the factory method from includes/islandora.ingest.inc

$fedora_object = islandora_ingest_get_object($content_models, $collection_pid, 'isMemberOf', $namespace);

### Label the object 

$fedora_object->label = “my new object”;

### Build  datastream

$datastream_id = “TN”;
$new_datastream = $fedora_object->constructDatastream($datastream_id);

### Set label, mimetype, and content as a minimum. Content may come from url, string, or file

$new_datastream->label = 'TN';
$new_datastream->mimetype = 'image/png';
$new_datastream->setContentFromUrl(URL_TO_THUMBNAIL);

### Add datastream to object

$fedora_object->ingestDatastream($new_datastream);

### Manipulate object's RELS-EXT

$fedora_object->relationships->remove(FEDORA_MODEL_URI, 'hasModel', 'islandora:collectionCModel');

$fedora_object->relationships->add(FEDORA_MODEL_URI, 'hasModel', 'islandora:imageCModel');

### Ingest object into fedora repository

$new_fedora_object = islandora_ingest_add_object($fedora_object);

### Obtaining reference to existing Fedora object.

$pid = “test:1”;
$fedora_object = islandora_object_load($pid);

### Purge Object

$fedora_object->repository->purgeObject($pid);

## Datastreams.

### Get all datastreams as an array
$datastreams = $fedora_object->repository->api->a->listDatastreams($pid);

### Get individual datastream by DSID

$datastream = $fedora_object['dsid'];

### Get properties of Datastream.

$pid = $datastream->id;

### All datastream properties. Not case sensitive.
  label
  controlGroup
  versionable
  state
  mimetype
  format
  size
  checksum
  checksumType
  createdDate
  content
  url
  location
  logMessage

### Iterate through datastreams in an object.

foreach($fedora_object as $datastream){
  print $datastream->id . " " . $datastream->id . "\n";;
}

### Properties can be accessed or mutated.

$old_mime = $datastream->mimeType;
$datastream->mimeType = “new/mimetype”;
$datastream->content = file_get_contents('http://myexample.com/sample.jpg')); 