{toc}

h1. Coding Standards

The Islandora module is to follow the [Drupal coding standards|http://drupal.org/coding-standards]. This will be tested at commit time by the [coder module|http://drupal.org/project/coder] . In order to make things easier try to test your code with the coder module before committing code to the islandora GIT. There are also some great pages on the [Drupal wiki|http://drupal.org/node/147789] about how to setup your favorite IDE to use the Drupal standards.

Here are a couple ones:
[Netbeans|http://drupal.org/node/1019816]
[VIM|http://drupal.org/node/29325] (my favorite)


h1. Documentation

This page covers the standards for documentation in Islandora code. Most of this page is taken directly from the [Drupal Doxygen and comment formatting conventions|http://drupal.org/node/1354]. There have been some modififcations specifically for Islandora. Where there is question refer to the Drupal standards.

There are two types of comments: in-line and headers. In-line comments  are comments that are within functions. In Islandora, documentation headers  on functions, classes, constants, etc. are specially-formatted comments  used to build the API and developer documentation.  The system for extracting documentation from the header comments uses  the[Doxygen generation system|http://www.doxygen.org/], and since the documentation is extracted  directly from the sources, it is much easier to keep the documentation  consistent with the source code.

There is an excellent[Doxygen manual|http://www.stack.nl/~dimitri/doxygen/manual.html] at the Doxygen site. This page describes the Islandora implementation of  Doxygen, and our standards for both in-line and header comments.

h2. General documentation standards

These standards apply to both in-line and header comments:
* All documentation and comments should form proper sentences and use proper grammar and punctuation.
* Sentences should be separated by single spaces.
* Comments and variable names should be in English, and use US English spelling (e.g., "color" not "colour").
* All caps are used in comments only when referencing constants, for example TRUE
* Comments should be word-wrapped if the line length would exceed 80  characters (i.e., go past the 80th column). They should be as long as  possible within the 80-character limit.

h2. In-line comment standards

Non-header or in-line comments are strongly encouraged. A general  rule of thumb is that if you look at a section of code and think "Wow, I  don't want to try and describe that", you need to comment it before you  forget how it works. Comments should be on a separate line immediately  before the code line or block they reference. For example:

{code}
// Unselect all other contact categories.
db_query('UPDATE {contact} SET selected = 0');
{code}
If each line of a list needs a separate comment, the comments may be  given on the same line and may be formatted to a uniform indent for  readability.

C style comments (/\* \*/) and standard C+\+ comments (//) are both fine, though the former is discouraged within functions (even for multiple lines, repeat the // single-line comment). Use of Perl/shell style comments (#) is discouraged.

h2. General header documentation syntax

To document a block of code, such as a file, function, class, method, constant, etc., the syntax we use is:

{code}
/**
 * Documentation here.
 */
{code}
Doxygen will parse any comments located in such a block.

Our style is to  use as few Doxygen-specific commands as possible, so as to keep the  source legible. Any mentions of functions, classes, file names, topics,  etc. within the documentation will automatically link to the referenced  code, so typically no markup need be introduced to produce links. _Is this true using our doxygen system? Should we use more doxygen commands?_

h3. Doxygen directives - general notes

{code}
/**
 * Summary here; one sentence on one line (should not, but can exceed 80 chars).
 *
 * A more detailed description goes here.
 *
 * A blank line forms a paragraph. There should be no trailing white-space
 * anywhere.
 *
 * @param $first
 *   "@param" is a Doxygen directive to describe a function parameter. Like some
 *   other directives, it takes a term/summary on the same line and a
 *   description (this text) indented by 2 spaces on the next line. All
 *   descriptive text should wrap at 80 chars, without going over.
 *   Newlines are NOT supported within directives; if a newline would be before
 *   this text, it would be appended to the general description above.
 * @param $second
 *   There should be no newline between multiple directives (of the same type).
 * @param $third
 *   (optional) TRUE if Third should be done. Defaults to FALSE.
 *   Only optional parameters are explicitly stated as such. The description
 *   should clarify the default value if omitted.
 *
 * @return *   "@return" is a different Doxygen directive to describe the return value of
 *   a function, if there is any.
 */
function mymodule_foo($first, $second, $third = FALSE) {
}
{code}

h3. Lists

{code}
 * @param $variables
 *   An associative array containing:
 *   - tags: An array of labels for the controls in the pager:
 *     - first: A string to use for the first pager element.
 *     - last: A string to use for the last pager element.
 *   - element: (optional) Integer to distinguish between multiple pagers on one
 *     page. Defaults to 0 (zero). *   - style: Integer for the style, one of the following constants:
 *     - PAGER_FULL: (default) Full pager.
 *     - PAGER_MINI: Mini pager.
 *   Any further description - still belonging to the same param, but not part
 *   of the list.
 *
 * This no longer belongs to the param.
{code}
Lists can appear anywhere in Doxygen. The documentation parser requires  you to follow a strict syntax to make them appear correctly in the  parsed HTML output:
* A hyphen is used to indicate the list bullet. The hyphen is aligned  with (uses the same indentation level as) the paragraph before it, with  no newline before or after the list.
* No newlines between list items in the same list.
* Each list item starts with the key, followed by a colon, followed by  a space, followed by the key description. The key description starts  with a capital letter and ends with a period.
* If the list has no keys, start each list item with a capital letter and end with a period.
* The keys should not be put in quotes unless they contain colons (which is unlikely).
* If a list element is optional or default, indicate (optional) or (default) after the colon and before the key description.
* If a list item exceeds 80 chars, it needs to wrap, and the following  lines need to be aligned with the key (indented by 2 more spaces).
* For text after the list that needs to be in the same block, use the same alignment/indentation as the initial text.
* Again: within a Doxygen directive, or within a list, blank lines are NOT supported.
* Lists can appear within lists, and the same rules apply recursively.

h3. See Also sections

{code}
/**
 * (rest of function/file/etc. header)
 *
 * @see foo_bar()
 * @see ajax.inc
 * @see MyModuleClass
 * @see MyClass::myMethod()
 * @see groupname
 * @see http://drupal.org/node/1354
 */
{code}
The @see directive may be used to link to (existing) functions, files,  classes, methods, constants, groups/topics, URLs, etc.  @see directives  should always be placed on their own line, and generally at the bottom  of the documentation header. Use the same format in @see that you would  for automatic links (see below).

h3. Links

{code}
/**
 * (rest of function/file/etc. header)
 *
 * See also @link group_name Link text @endlink
 */
{code}
The @link directive may be used to output a HTML link in line with the  text.

You can also use this to make a link to a particular URL (but it is  only necessary if you want the link text to be something other than the  URL itself). Example:

{code}
* @link http://example.com Link text goes here @endlink
{code}

h3. Automatic links

{code}
 * This function invokes hook_foo() on all implementing modules.
 * It calls MyClass::methodName(), which includes foo.module as
 * a side effect.
{code}
Any function, file, constant, class, etc. in the documentation will  automatically be linked to the page where that item is documented  (assuming that item has a doxygen header). For functions and methods,  you must include () after the function/method name to get the link. For  files, just put the file name in (not the path to the file).


h3. Code samples

{code}
 * Example usage:
 * @code
 *   mymodule_print('Hello World!');
 * @endcode
 * Text to immediately follow the code block.
{code}
Code examples can be embedded in the Doxygen documentation using @code and @endcode directives.  Any code in between will be output preformatted.

h3. Todos

{noformat}
/**
 * @todo Remove this in D8.
 * @todo Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam
 *   nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed
 *   diam voluptua.
 */
{noformat}
To document known issues and development tasks in code, @todo statements  may be used.  Each @todo should form an atomic task.  They should wrap  at 80 chars, if required.  Additionally, any following lines should be  indented by 2 spaces, to clarify where the @todo starts and ends.

{code}
 // @todo Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam
 //   nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat,
 //   sed diam voluptua.
 // We explicitly delete all comments.
 comment_delete($cid);
{code}
@todo statements in inline comments follow the same rules as above, especially regarding indentation of subsequent comments.

h2. Documenting files

Each file should start with a comment describing what the file does. For example:

{code}
/**
 * @file
 * The theme system, which controls the output of Drupal.
 *
 * The theme system allows for nearly all output of the Drupal system to be
 * customized by user themes.
 */
{code}
The line immediately following the @file directive is a *summary* that will be shown in the list of all file in the generated documentation. If the line begins with a verb, that  verb should be in present tense, e.g., "Handles file uploads."  Further  description may follow after a blank line.


h2. Documenting functions and methods

All functions and methods, whether meant to be private or public,  should be documented. A function documentation block should immediately  precede the declaration of the function itself. For example:

{code}
/**
 * Verifies the syntax of the given e-mail address.
 *
 * Empty e-mail addresses are allowed. See RFC 2822 for details.
 *
 * @param $mail
 *   A string containing an email address.
 *
 * @return
 *   TRUE if the address is in a valid format, and FALSE if it isn't.
 */
function valid_email_address($mail) {
{code}


After the long description, each parameter should be listed with a @param directive, with a description indented by two extra spaces on the  following line or lines. If there are no parameters, omit the @param section entirely. Do not include any blank lines in the @param section.

After all the parameters, a @return directive should be used to document the return value if there is one. There should be a blank line between the @param section and @return directive.
If there is no return value, omit the @return directive entirely.

Functions that are easily described in one line may use the function summary only, for example:

{code}
/**
 * Converts an associative array to an anonymous object.
 */
function mymodule_array2object($array) {
{code}
If the abbreviated syntax is used, the parameters and return value must be described within the one-line summary.


If the data type of a parameter or return value is not obvious or  expected to be of a special class or interface, it is recommended to  specify the data type in the @param or @return directive:

{code}
/**
 * Executes an arbitrary query string against the active database.
 *
 * Do not use this function for INSERT, UPDATE, or DELETE queries. Those should
 * be handled via the appropriate query builder factory. Use this function for
 * SELECT queries that do not require a query builder.
 *
 * @param object $query
 *   The prepared statement query to run. Although it will accept both named and
 *   unnamed placeholders, named placeholders are strongly preferred as they are
 *   more self-documenting.
 * @param array $args
 *   An array of values to substitute into the query. If the query uses named
 *   placeholders, this is an associative array in any order. If the query uses
 *   unnamed placeholders (?), this is an indexed array and the order must match
 *   the order of placeholders in the query string.
 * @param array $options
 *   An array of options to control how the query operates.
 *
 * @return DatabaseStatementInterface
 *   A prepared statement object, already executed.
 *
 * @see DatabaseConnection::defaultOptions()
 */
function db_query($query, array $args = array(), array $options = array()) {
  // ...
}
{code}
Primitive data types, such as int or string, are not specified.  It is  recommended to specify classes and interfaces. If the parameter or  return value is an array, or (anonymous/generic) object, you can specify  the type if it would add clarity to the documentation. If for any  reason, a primitive data type needs to be specified, use the lower-case  data type name, e.g. "array". Also, make sure to use the most general  class/interface possible. E.g., document the return value of db_select()  to be a SelectQueryInterface, not a particular class that implements  SelectQuery.

h2. Documenting classes and interfaces

Each class and interface should have a doxygen documentation block,  and each member variable, constant, and function/method within the class  or interface should also have its own documentation block. Example:

{code}
/**
 * Represents a prepared statement.
 */
interfaceDatabaseStatementInterfaceextendsTraversable{

  /**
   * Executes a prepared statement.
   *
   * @param array $args
   *   Array of values to substitute into the query.
   * @param array $options
   *   Array of options for this query.
   *
   * @return
   *   TRUE on success, FALSE on failure.
   */
  public functionexecute($args= array(),$options= array());
}

/**
 * Represents a prepared statement.
 *
 * Default implementation of DatabaseStatementInterface.
 */
classDatabaseStatementBaseextendsPDOStatementimplementsDatabaseStatementInterface{

  /**
   * The database connection object for this statement DatabaseConnection.
   *
   * @var DatabaseConnection
   */
  public$dbh;

  /**
   * Constructs a DatabaseStatementBase object.
   *
   * @param DatabaseConnection $dbh
   *   Database connection object.
   */
  protected function__construct($dbh) {
   // Function body here.
  }

  /**
   * Implements DatabaseStatementInterface::execute().
   *
   * Optional explanation of the specifics of this implementation goes here.
   */
  public functionexecute($args= array(),$options= array()) {
    // Function body here.
  }

  /**
   * Returns the foo information.
   *
   * @return object
   *   The foo information as an object.
   *
   * @throws MyFooUndefinedException
   */
  public functiongetFoo() {
    // Function body here.
  }

  /**
   * Overrides PDOStatement::fetchAssoc().
   *
   * Optional explanation of the specifics of this override goes here.
   */
  public functionfetchAssoc() {
    // Call PDOStatement::fetch to fetch the row.
    return$this->fetch(PDO::FETCH_ASSOC);
  }
}
{code}
Notes:
* Leave a blank line between class declaration and first docblock.
* Use a 3rd person verb to begin the description of a class, interface, or method (e.g. Represents not Represent).
* For a member variable, use @var to tell what data type the variable is.
* Use @throws if your method can throw an exception, followed by the  name of the exception class. If the exception class is not specific  enough to explain why the exception will be thrown, you should probably  define a new exception class.
* Make sure when documenting function and method return values, as  well as member variable types, to use the most general class/interface  possible. E.g., document the return value of db_select() to be a  SelectQueryInterface, not a particular class that implements  SelectQuery.

h2. Documenting Islandora interaction with Fedora

Whenever we interact with Fedora in the comments using either:
* @throws
* @return

we need to document what is returned on error and what state the Fedora is left in, so that the error can be reported through Drupal instead of failing silently and whoever is calling the API can make a choice about what to do next.

h1. Generating Islandora documentation with Doxygen

In order to generate the documentation you need the doxygen package installed.

Download this [file|^Doxyfile] to your modules/fedora_repository folder and run the command:


{code}
 doxygen Doxyfile
{code}
after the command finishes running the documentation can be found in _documentation/html/index.html_

Within the Doxyfile if you change the line:


{code}
EXTRACT_ALL            = YES
{code}
to

{code}
EXTRACT_ALL            = NO
{code}
Then doxygen will only extract information from documented files, instead of trying to extract information from all files. 