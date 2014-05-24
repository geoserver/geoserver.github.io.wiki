GSIP 35 - WMS Decorations
=========================

Overview
--------

{excerpt}WMS decorations provide a framework for visually annotating
images from WMS with absolute (rather than spatial) positioning.&nbsp;
Examples of decorations include compasses, scalebars, and
watermarks.{excerpt}\
[Motivation|\#motivation]\
[Proposal|\#proposal]\
[Backwards Compatability|\#backwardscompatibility]\
[Feedback|\#feedback]\
[Voting|\#voting]\
[Links|\#links]

#### Proposed By

#### Assigned to Release

1.7.4

#### State

Under Discussion

{anchor:motivation}

Motivation
----------

The WMS Decoration module is one that has gathered some interest and
would be useful for generating single-file, annotated maps.&nbsp; One
use-case (the one that motivated the implementation of this module in
the first place) is as a ‘Save current view’ button for a web mapping
application which includes such annotations.

{anchor:proposal}

Proposal
--------

The WMS Decoration feature is described at the [GEOS:WMS Decorations]
wiki page.&nbsp; There are some known issues:

\\\* Requesting a decorated wms image causes geoserver to ignore the
global watermark setting

\\\* The legend decoration as implemented has no support for the
(excellent) raster legends that geoserver now generates.

\\\* Metatiling is broken in decorated wms output.

&nbsp;Obviously, these will be fixed before including the layout code in
a GeoServer release.\
\\\\

Codewise, the following changes will be made:

\\\* Move the Decoration, DecorationLayout, and decoration
implementation classes into the core WMS module.

\\\* Merge the modifications made in DecoratedRasterMapProducer to
DefaultRasterMapProducer\
\\\\

To users, the feature will be available via a format\_option on
GeoServer raster output. &nbsp;

format\_options=layout:<id>

The layout id from the format options will have a 1:1 correlation with
XML files in the configuration directory, in layouts/<id>.xml.&nbsp; If
a user wants to disable layout support, he needs only clear out this
directory (or rename it, if he wants to keep the layouts around for
future use.)&nbsp; See the wiki page for details.\
\\\\

{anchor:feedback}

Feedback
--------

This section should contain feedback provided by PSC members who may
have a problem with the proposal.

{anchor:backwardscompatibility}

Backwards Compatibility
-----------------------

WMS decorations must be activated by a format option, so clients that
are unaware of decorations will not be affected by them.

{anchor:voting}

Voting
------

Andrea Aime:\
Alessio Fabiani \\+1\
Simone Giannecchini:+1\
Justin Deoliveira: \\+1\
Jody Garnett: \\+1\
Rob Atkinson:

{anchor:links}

Links
-----

[[http://jira.codehaus.org/browse/GEOS-2815](http://jira.codehaus.org/browse/GEOS-2815)]

[[http://geoserver.org/display/GEOS/WMS+Decorations](http://geoserver.org/display/GEOS/WMS+Decorations)]

&nbsp;[[http://sourceforge.net/mailarchive/forum.php?thread\_name=1237821748.5371.99.camel%40localhost.localdomain&forum\_name=geoserver-devel](http://sourceforge.net/mailarchive/forum.php?thread_name=1237821748.5371.99.camel%40localhost.localdomain&forum_name=geoserver-devel)]
