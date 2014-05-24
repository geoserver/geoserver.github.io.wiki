GSIP 50 - GML 3.2 Support
=========================

Overview
--------

{excerpt}Initial GML 3.2 support.{excerpt}

{toc:maxLevel=2}

#### Proposed By

Justin Deoliveira

#### Assigned to Release

GeoServer 2.1.

#### State

Under Discussion, In Progress, **Completed**, Rejected, Deferred

{anchor:motivation}

Motivation
----------

To support GML 3.2 output and GML 3.2 application schemas.

{anchor:proposal}

Proposal
--------

The basic proposal is to create a gml 3.2 output for WFS. To do so
support for encoding GML 3.2 will be developed at the geotools. Since
gml 3.2 won’t currently validate within WFS 1.1 some initial support for
WFS 2.0 will also be developed.

This proposal involves:

-   generating initial bindings for GML 3.2, WFS 2.0, and FES 2.0 in
    GeoTools
-   creating a GML 3.2 DescribeFeatureType output format
-   creating a GML 3.2 GetFeature output format

Implementation has already begun and is available here:

[http://github.com/jdeolive/geotools/tree/gml32](http://github.com/jdeolive/geotools/tree/gml32)\

[http://github.com/jdeolive/geoserver/tree/gml32](http://github.com/jdeolive/geoserver/tree/gml32)

{anchor:feedback}

Feedback
--------

This section should contain feedback provided by PSC members who may
have a problem with the proposal.

{anchor:backwardscompatibility}

Backwards Compatibility
-----------------------

None, all the functionality is new and does not affect existing code.

{anchor:voting}

Voting
------

Andrea Aime: +1\
Simone Giannecchini: \
Alessio Fabiani:\
Jody Garnett: +1\
Chris Holmes:\
Rob Atkinson: +1\
Ben Caradoc Davies: +1\
Mark Leslie:

{anchor:links}

Links
-----

[JIRA Task](http://jira.codehaus.org/browse/GEOS-4123) \
[Email Discussion|]\
[Wiki Page|]
