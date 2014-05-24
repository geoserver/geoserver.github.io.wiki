GSIP 39 - Promote app-schema to extension
=========================================

Overview
--------

{excerpt}Promote the app-schema community module to an
extension.{excerpt}\
{toc:maxLevel=2}

#### Proposed By

Ben Caradoc Davies

#### Assigned to Release

Geoserver 2.0\_beta2

#### State

Under Discussion

Motivation
----------

Application schema support has been available in an optional profile
since the completion of GSIP 31. The GeoServer community module contains
only unit tests. Promoting this module to extension would allow the
underlying GeoTools gt-app-schema module to be bundled for release as a
GeoServer extension.

Proposal
--------

-   Move the app-schema community module to extension.
-   Create assembly configuration information for the app-schema module

Feedback
--------

This section should contain feedback provided by PSC members who may
have a problem with the proposal.

{anchor:backwardscompatibility}

Backwards Compatibility
-----------------------

State here any backwards compatibility issues.

{anchor:voting}

Voting
------

Alessio Fabiani\
Andrea Aime: \\+1\
Chris Holmes \\+1\
Jody Garnett: \\+1\
Justin Deoliveira: \\+1\
Rob Atkinson: \\+1\
Simone Giannecchini \\+1

{anchor:links}

Links
-----

[Application Schema
Tutorial](http://docs.geoserver.org/trunk/user/tutorials/app-schema/app-schema-tutorial.html)
\
[GEOS–3250](http://jira.codehaus.org/browse/GEOS-3250) \
[Email Discussion|]\
[Wiki Page|]
