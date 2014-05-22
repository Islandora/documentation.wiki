The Islandora XML Forms module marries the functionality of the Drupal Form API with a custom-built XML Form Builder to generate Drupal forms that can be used to save XML metadata as a datastream appended to an object. Most functionality provided by the XML Form Builder is available through APIs, hooks, and a defined XML structure that allows XML forms to be generated and integrated into Islandora solution packs programmatically.

While primarily intended for programmatic XML form functionality, this guide also contain principles and guidelines potentially useful when creating XML forms using the XML Form Builder GUI.

***

# Table of Contents

> [Structure of an XML Form Definition](#structure-of-an-xml-form-definition)
>
>> [Basic XML form definition structure](#basic-xml-form-definition-structure)
>>
>> [The form definition properties element](#the-form-definition-properties-element)
>>
>> [Form element actions](#form-element-actions)
>>
>> [The form properties element](#the-form-properties-element)
>>
>> [Form children](#form-children)
>>
>> [Drupal Form API element types supported by XML forms](#drupal-form-api-element-types-supported-by-xml-forms)
>>
>> [Making form elements repeatable](#making-form-elements-repeatable)
>>
>> [The interpreted Drupal form array](#the-interpreted-drupal-form-array)
>
> [XML Form Hooks](#xml-form-hooks)
>
>> [Adding a form to the list of forms](#adding-a-form-to-the-list-of-forms)
>>
>> [Adding a form association to a form](#adding-a-form-association-to-a-form)
>>
>> [Adding an XSLT transformation to the list of available transformations](#adding-an-xslt-transformation-to-the-list-of-available-transformations)
>
> [Using Form Alter Hooks On XML Forms](#using-form-alter-hooks-on-xml-forms)
>
>> [Altering an initial ingest form with ingest steps](#altering-an-initial-ingest-form-with-ingest-steps)
>>
>> [Altering a datastream 'edit' form](#altering-a-datastream-edit-form)
>>
>> [Narrowing the scope of the form alteration](#narrowing-the-scope-of-the-form-alteration)
>>
>> [Making the actual alteration](#making-the-actual-alteration)

# Structure Of An XML Form Definition

XML form definitions are a modified XML versions of Drupal forms that contain additional elements recognized by the XML Forms module as being pertinent to XML metadata generation and modification. These XML forms are translated into Drupal form arrays when a user attempts to ingest or edit a datastream with an appropriate form association.

This guide skips over large chunks of required and otherwise valid XML form elements and properties in the name of simplicity and organization. If you'd like to follow along with this guide using an actual complete form definition, navigate to 'admin/islandora/xmlform' on an Islandora installation and export one of the forms there.

***

#### Basic XML form definition structure

```xml
<?xml version="1.0"?>
<definition xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" version="3">
  <properties/>
  <form>
      <properties/>
      <children/>
  </form>
</definition>
```

***

#### The form definition properties element

The form definition properties element defines global properties of the form, and generally contains the following elements:

```xml
<properties>
    <root_name>The root element of the XML metadata you wish to generate.</root_name>
    <schema_uri>An optional schema URI to use for this form.</schema_uri>
    <namespaces default="default namespace URI">
        <namespace prefix="namespace_prefix">URI to use for this namespace</namespace>
        <!-- There can be multiple of these -->
    </namespaces>
</properties>
```

***

#### Form element actions

Form elements that represent XML elements that will ultimately go into your XML metadata have four `#actions` properties - `create`, `read`, `update` and `delete`, that can be manipulated to change what happens when one of those four actions are taken on the form:

```xml
<element name="elementName">
    <actions>
        <create>
            <context>The context from which to create this element (generally parent).</context>
            <path>The xpath to the node when it is being created (generally self::node()).</path>
            <type>The type of node to create (element, attribute or xml).</type>
            <value>The value of the node (an XML snippet if the type is xml, or the element name if it is an element).</value>
        </create>
        <read>
            <path>The xpath to the node when reading it from the form (generally a namespaced version of the node, e.g. mods:title).</path>
            <context>The context from which to read the element (generally from the parent).</context>
        </read>
        <update>
            <path>The xpath to the node when updating it on the form (generally self::node()).</path>
            <context>The context from which to update the node (generally self).</context>
        </update>
        <delete>
            <!-- This field is generally left with the value NULL, as no output is required from a deleted node. -->
        </delete>
    </actions>
</element>
```

***

#### The form properties element

The form properties element represents the properties of the top-level element of your form, and should include an `<action><read><read/></action>` entry, as well as `<type>form</type>`.

***

#### Form children

Form children are structured similarly to a Drupal form array, minus the hashes at the beginning of properties:

```xml
<children>
    <element name="elementName">
        <properties>
            <type>The Drupal Form API element type</type>
            <!-- Additional Form API properties can go here. -->
            <actions>
                <!-- Actions, as described above, can be placed here. -->
            </actions>
        </properties>
        <children>
            <!-- Additional child elements underneath this element can go here. -->
        </children>
    </element>
</children>
```

***

#### Drupal Form API element types supported by XML forms

Not all Drupal Form API element types work correctly on forms. Generally, XML forms are limited to the following types, although other types have been known to work:

Type|Description
----|-----------
`form`|This should be reserved for the form itself.
`textfield`|A single line of text.
`textarea`|A scrolling, manipulateable text box.
`checkbox` or `checkboxes`| A single check box, or a series of them. Requires `#options` to be set.
`select`|A drop-down select box. Requires `#options` to be set.
`date`|A date selector.
`hidden`|Used to set hidden properties or nodes.
`value`|Used to force a value onto the output XML.
`markup`|Generally used in XML forms to designate an invisible form node that has no value but has children, e.g. the `titleInfo` node in MODS `titleInfo/title`.
`fieldset`|Used in the same way as `markup`, but in a way that allows the section to be visible on the form.
`vertical_tabs`|Can be used to contain elements across tabs for ease of reading.
`tabs` and `tabpanel`|Used together to create repeatable sections of elements (see "Making form elements repeatable" below).
`tags` and `tag`|Used together to create single repeatable elements (see "Making form elements repeatable" below).
`creative_commons`|A custom Islandora XML Forms type that allows for the creation of Creative Commons form elements.

***

#### Making form elements repeatable

**Single elements:**

Use a parent `tags` element representing the node title, with a child `tag` element containing all the XML form actions, e.g.:

```xml
<element name="repeatableElement">
    <properties>
        <type>tags</type>
        <description>Repeatable element description.</description>
        <title>Repeatable element title.</title>
        <access>TRUE</access>
    </properties>
    <children>
        <element name="0">
            <!-- The element is given the name of '0' here as a placeholder; it doesn't actually need a specific name. -->
            <properties>
                <type>tag</type>
                <actions>
                  <!-- Relevant actions go here. -->
                </actions>
                <!-- The rest of the standard repeatable elements go down here. -->
            </properties>
        </element>
    </children>
</element>
```

***

**Multiple elements grouped together by a parent node:**

Use a parent `tabs` element representing the repeatable elements' parent, with a child `tabpanel` element containing all the child elements, e.g.:

```xml
<element name="repeatableSection">
    <properties>
        <type>tabs</type>
        <description>Description of what goes in this section of form elelements.</description>
        <title>A set of tabs</title>
        <access>TRUE</access>
    </properties>
    <children>
        <element name="0">
            <!-- The element is given the name of '0' here as a placeholder; it doesn't actually need a specific name. -->
            <properties>
                <type>tabpanel</type>
                <access>TRUE</access>
                <actions>
                    <!-- Relevant actions for this parent node go here. -->
                </actions>
            </properties>
            <children>
                <!-- The child elements being grouped together go here. -->
            </children>
        </element>
    </children>
</element>
```

Grouped together elements can be further nested underneath grouped together elements using the same method.

***

#### The interpreted Drupal form array

Note that this does **NOT** represent a complete Drupal form array, but simply serves to show where the above XML form elements fall into the Drupal `$form` array.

```php
array(
  '#type' => 'form',
  // Other global form properties can be found up here.
  '#actions' => array(
    'create' => NULL,
    'read' => 'Top-level xpath',
    'write' => NULL,
    'delete' => NULL,
  ),
  'child_1' => array(
    '#type' => 'textfield',
    '#description' => 'Description',
    '#default_value' => 'value',
    // Other Drupal FAPI elements go here.
    '#actions' => array(), // Actions for this element go here.
  ),
  'child_2' => array(
    '#type' => 'fieldset',
    // Other Drupal FAPI elements go here.
    '#actions' => array(), // Actions for this element go here.
    'subchild' => array(
      '#type' => 'select',
      '#options' => array(
        'associative array' => 'of options',
      ),
      '#actions' => array(), // Actions for this element go here.
      // Other Drupal FAPI elements go here.
    ),
  ),
  // The rest of the form elements are down here.
  // Additional form properties can be found here.
);
```

***

# XML Form Hooks

As of writing, Islandora XML Forms supports the use of three hooks for programmatically adding forms, form associations, and XSLT transformations to the XML Forms module.

Hooks in this section and throughout assume they are being created in a module called **'my_module'**.

Note that in all cases asking for a path below, it is highly recommended to store XML and XSLT files in your module's 'xml' and 'xslt' folders, and use `drupal_get_path()` to find the path to the module containing the file in question, e.g.:

```php
$path = drupal_get_path('module', 'my_module');
$path_to_xml = "{$path}/xml/xml.xml";
$path_to_xslt = "{$path}/xslt/xslt.xslt";
```

***

#### Adding a form to the list of forms

Hook: `hook_islandora_xml_form_builder_forms()`

Usage:

```php
function my_module_islandora_xml_form_builder_forms() {
  $forms = array();
  return array(
    'Form Name' => array( // This unique form name will show up as the form title in admin/islandora/xmlform.
      'form_file' => 'path/to/form/definition/file.xml', // This should be the full path to the form definition.,
    ),
  );
}
```

***

#### Adding a form association to a form

Hook: `hook_islandora_xml_form_builder_form_associations()`

Note that `hook_islandora_content_model_forms_form_associations()` accomplishes the same thing, but is deprecated and should not be used.

Usage:

```php
function my_module_islandora_xml_form_builder_form_associations() {
  return array(
    // By convention, the unique name should start with your module's name.
    'my_module_unique_assoication_name' => array(
      'content_model' => 'content_model:pid',
      'form_name' => 'Form Name', // This is defined above using the islandora_xml_form_builder_forms hook.
      'dsid' => 'DSID',
      'title_field' => array('titleInfo', 'title'), // An array of the elements required to go through in order to get to your desired title.
      'transform' => 'transform.xslt', // This is defined below from the xml_form_builder_get_transforms hook. Use 'No Transform' to pass on this option.
      'template' => 'path/to/template.xml', // Use FALSE for no template.
    ),
  );
}
```

***

#### Adding an XSLT transformation to the list of available transformations

Hook: `hook_xml_form_builder_get_transformations()`

Usage:

```php
function hook_xml_form_builder_get_transforms() {
  return array(
    'transform.xslt' => 'path/to/transform.xslt', // This transform name is used by the form association hook.
  );
}
```

***

# Using Form Alter Hooks On XML Forms

Because Islandora XML Forms are rendered using Drupal's Form API, they are able to be manipulated using Drupal form alteration hooks. The simplest way to do this is using `hook_form_FORM_ID_form_alter()`.

***

#### Altering an initial ingest form with ingest steps

```php
function my_module_form_xml_form_builder_edit_datastream_form_alter(&$form, &$form_state, $form_id) {
  /**
   * Form alterations go here.
   */
}
```

***

#### Altering a datastream 'edit' form

```php
function my_module_form_xml_form_builder_ingest_form_alter(&$form, &$form_state, $form_id) {
  /**
   * Form alterations go here.
   */
}
```

***

#### Narrowing the scope of the form alteration

A module that implements `hook_form_xml_form_builder_edit_datastream_form_alter()` or `hook_form_xml_form_builder_ingest_form_alter()` will make alterations to any ingest or edit form. To narrow down the selection, several array elements stored in the `$form_state` can be used to filter the form alteration hook, e.g.:

**When altering an initial ingest form with ingest steps:**

Form State Element|Description
------------------|-----------
`$form_state['islandora']['step_storage']['xml_form_builder_metadata_step']['association']['id']`|The key of a form association hook implementation, such as `'my_module_unique_assoication_name'` in the example above.
`$form_state['islandora']['step_storage']['xml_form_builder_metadata_step']['association']['VALUE']`|One of the values from an association hook implementation, such as `form_name`, `content_model` or `dsid`.
`$form_state['islandora']['shared_storage']['parent']`|The PID of the parent collection.

**When altering a datastream 'edit' form:**

Form State Element|Description
------------------|-----------
`$form_state['association']['id']`|The key of a form association hook implementation, such as `'my_module_unique_assoication_name'` in the example above.
`$form_state['association']['VALUE']`|One of the VALUEs from an association hook implementation, such as `form_name`, `content_model` or `dsid`.
`$form_state['association']['datastream']`|The IslandoraFedoraDatastream object currently being manipulated.

Using these and other `$form_state` values, you can narrow down your form alteration like so:

```php
/**
 * Makes form alterations to any datastream 'edit' form using the 'my_module_unique_assoication_name' association.
 */
function my_module_form_xml_form_builder_edit_datastream_form_alter(&$form, &$form_state, $form_id) {
  if (isset($form_state['association']['id'])) {
    if ($form_state['association']['id'] == 'my_module_unique_assoication_name') {
      /**
       * Form alterations go here.
       */
    }
  }
}
```

***

#### Making the actual alteration

Because of the broad level of crossover between XML forms and Drupal forms, nearly any alteration supported by the Drupal Form API is also supported by XML forms. Some examples:

```php
function my_module_form_xml_form_builder_edit_datastream_form_alter(&$form, &$form_state, $form_id) {
  /**
   * Removing an element from the form.
   */
  unset($form['language']);
  /**
   * Adding the '#collapsible' property to a fieldset.
   */
  $form['physicalDescription']['#collapsible'] = TRUE;
  /**
   * Adding #options to a select field.
   */
  $form['typeOfResource']['#options']['new option'] = 'new option';
  /**
   * Rendering an element invisible and giving it a value.
   */
  $form['accessCondition']['#type'] = 'value';
  $form['accessCondition']['#value'] = 'Copyright Information';
  /**
   * Using a form state to hide an element based on another element's value.
   * In this case, we're removing the 'country' element if the selected continent is Antarctica.
   */
  $form['subject']['hierarchicalGeographic']['country']['#states'] = array(
    'invisible' => array(':input[name="subject[hierarchicalGeographic][continent]"]' => array('value' => 'Antarctica')),
  );
}
```

***