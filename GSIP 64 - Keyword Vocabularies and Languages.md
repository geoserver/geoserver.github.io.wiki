GSIP 64 - Keyword Vocabularies and Languages
============================================

Overview
--------

{excerpt}Supporting vocabulary and language attributes for keywords with
OGC services.{excerpt}

{toc:maxLevel=2}

#### Proposed By

Justin Deoliveira

#### Assigned to Release

2.1.x, trunk

#### State

Under Discussion, In Progress, **Completed**, Rejected, Deferred

{anchor:motivation}

Motivation
----------

Many OGC services allow keywords to contain additional attributes. WMS
1.3 allows a keyword to have a vocabulary. The OWS schema allows for a
keyword to specify a language. This proposal expands on current
GeoServer keyword support in support of this.

{anchor:proposal}

Proposal
--------

For the quick version see the current
[patch|[https://github.com/jdeolive/geoserver/commit/256f9037924bf6866495e2f72b3072cd443df0cf](https://github.com/jdeolive/geoserver/commit/256f9037924bf6866495e2f72b3072cd443df0cf)]

Currently keywords are implemented as a single string. For instance
consider the {{ServiceInfo}} interface:

{code}\
interface ServiceInfo {\
 …

/**\*\
** Keywords associated with the service.\
 \* \
 \* `uml.property name="keywords"
     */
    List<String> getKeywords();

    ...
}
{code}

Similarly so does {{ResourceInfo}}. The idea is to change this from a string to a domain object named {{KeywordInfo}} that can model the additional information:

{code}
interface KeywordInfo {
    /** the keyword value */
    String getValue();

    /** the language of the keyword, or null if none set */
    String getLanguage();

    /** the vocabulary of the keyword, or null if none set */
    String getVocabulary();
}
{code}

The {{ServiceInfo}} and {{ResourceInfo}} interfaces/classes will be changed to contain list of KeywordInfo rather than list of String. See [#backwardscompatibility] for details on how this affects the serialized representation.

The keyword editor is extended to allow for setting language and vocabulary from the UI.

!kw.jpg!

And the capabilities transformers are updated to output the values.

{code}
<Service>
  <Name>WMS</Name>
  ...
  <KeywordList>
   <Keyword vocabulary="something">foo</Keyword>
   <Keyword vocabulary="somethingElse">bar</Keyword>
   <Keyword vocabulary="">baz</Keyword>
  </KeywordList>
  ...
{code} 

{anchor:feedback}

h2. Feedback

{anchor:backwardscompatibility}

h2. Backwards Compatibility

Changing the keyword class leads to a different representation produced by xstream and hence changes the data directory format. However, with some XStream trickery this can be done in a 100% backward compatible way. Currently keyword persistence looks like the following:

{code}
  ...
 <keywords>
   <string>foo</string>
   <string>bar</string>
 </keywords>
  ...
{code}

The idea is to serialize KeywordInfo (via a custom XStreamPersister binding) as a simple string of the format:

{code}
<keyword>[`language=<language>;][`vocabulary=<vocabulary>]
{code}

As an example:

{code}
  ...
 <keywords>
   <string>foo`language=en;`vocabulary=something;</string>
   <string>bar`language=it;</string>\
 <string>baz@vocabulary=somethingElse;</string>\
 </keywords>\
 …\
{code}

In this way we don’t change the structure of the serialized format, and
hence don’t introduce any data directory incompatibilities. There is
however the forward compatibile issue that if someone adds keywords
(with one of the new attributes) with a new version, saves them, and
then reverts to an older geoserver the keyword strings will contain the
full serialized versions.

{anchor:voting}

Voting
------

Andrea Aime: +1\
Alessio Fabiani:\
Ben Caradoc Davies: \
Gabriel Roldan: +1\
Justin Deoliveira: +1 \
Jody Garnett: +1\
Mark Leslie: \
Simone Giannecchini:\
{anchor:links}

Links
-----

[JIRA Task](http://jira.codehaus.org/browse/GEOS-4658) \
[Email Discussion|]\
[Wiki Page|]
