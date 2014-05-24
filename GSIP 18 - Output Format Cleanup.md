GSIP 18 - Output Format Cleanup
===============================

Overview
--------

{excerpt}A cleanup of the Output Format apis in GeoServer.{excerpt}

[Motivation|\#motivation]\
[Proposal|\#proposal]\
[Backwards Compatability|\#backwardscompatibility]\
[Feedback|\#feedback]\
[Voting|\#voting]\
[Links|\#links]

#### Proposed By

Justin Deoliveira

#### Assigned to Release

1.7.0

#### State

Deferred

{anchor:motivation}

Motivation
----------

The output format api is one the most implemented and important
extension points in GeoServer. Currently there are a number of issues
with it.

#### Overlap Between WMS and WFS

Both WFS and WMS provide a way to plug-in output formats for
GetMap,GetFeatureInfo,GetFeature, and DescribeFeatureType operations.
There are a number of formats which apply to both services. Examples
include KML, SVG, and OpenLayers to name a few. Currently there is no
easy way to apply a single format to both services.

#### Format Code Integrated

All the output format code is “baked” into the wms and wfs modules.
Separating out each format into its own module would have benefits. The
most notable being the ability to release them as separate release
artifacts. Often it is the case that a full release must be done just to
release a small change to a particular output format.

#### Move From Delegate Pattern Confusing

In GeoServer 1.5 a new dispatch system was introduced. The dispatcher
treats an output format as a regular Response instance. This forces an
output format to extend Response, which has certain limitations, and is
confusing.

{anchor:proposal}

Proposal
--------

This proposal involves two major steps:

1.  Coming up with a new output format api
2.  Separating out current output formats into modules

#### OutputFormat API

The following class diagram summarizes the current state of the output
format apis in GeoServer:

![image](formats1.png)

The following class diagram summarizes the newly proposed output format
api:

![image](formats2.png)

##### OutputFormat

{code}\
interface OutputFormat {

/**\* Primary name of the format**/\
 String getName ();

/**\* Secondary names for the format**/\
 List<String> getAlias ();

/**\* Mime type of the format**/\
 String getMimeType ();

/**\* Content-disposition header, or null if not applicable**/\
 String getContentDisposition ();

/**\* Additional headers**/\
 Map<String,String> getContentHeaders ();\
}\
{code}

The base interface for all output formats. Contains methods for getting
at all the metadata for a single output format.

##### FeatureOutputFormat

{code}\
interface FeatureOutputFormat extends OutputFormat {

/**\* encodes a set of feature collection to a target output stream**/\
 void encode ( FeatureCollection[] features, OutputStream output) throws
IOException;

}\
{code}

An output format for features or vector data. This output format is used
in GetFeature, and GetFeatureInfo operations. It could possibly be used
by GetMap as well, although MapOutputFormat is more applicable.

##### MapOutputFormat

{code}\
interface MapOutputFormat extends OutputFormat {

/**\* encodes a map context to a target output stream**/\
 void encode ( WMSMapContext context, OutputStream output ) throws
IOException;\
}\
{code}

An output format for a full map context, handling both vector and raster
data, and the associated styling information. This format is used by the
GetMap operation.

##### SchemaOutputFormat

{code}\
interface MapOutputFormat extends OutputFormat {

/**\* encodes a set of feature types to a target output stream**/\
 void encode ( FeatureTypeInfo[] types, OutputStream output ) throws
IOException;\
}\
{code}

An output format for schemas or feature types. It is used by the
DescribeFeatureType operation.

### Implementing

Implementing these interfaces is similar to implementing the interfaces
as they live in GeoServer today. The interesting part is for output
format that wish to support both Feature and Map output. For instance,
consider KML:

{code}\
class KMLOutputFormat implements FeatureOutputFormat, MapOutputFormat {

void encode ( FeatureCollection[] features, OutputStream output ) {\
 …\
 }

void encode ( WMSMapContext context, OutputStream output ) {\
 …\
 }

}\
{code}

The upshot and benefit of this is that an output format can implement
both interfaces, while keeping all the code in a single class.

{anchor:feedback}

Feedback
--------

{anchor:backwardscompatibility}

Backwards Compatibility
-----------------------

{anchor:voting}

Voting
------

Andrea Aime: \
Alessio Fabiani\
Justin Deoliveira:\
Jody Garnett:\
Saul Farber:\
Rob Atkinson:

{anchor:links}

Links
-----

[JIRA Task|]\
[Email Discussion|]\
[Wiki Page|]
