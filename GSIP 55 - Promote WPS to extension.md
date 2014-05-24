GSIP 55 - Promote WPS to extension
==================================

Overview
--------

Promote WPS to extension.

[Motivation|\#motivation]\
[Proposal|\#proposal]\
[Backwards Compatability|\#backwardscompatibility]\
[Feedback|\#feedback]\
[Voting|\#voting]\
[Links|\#links]

#### Proposed By

Andrea Aime

#### Assigned to Release

2.1.0

#### State

Under Discussion, In Progress, **Completed**, Rejected, Deferred

Motivation
----------

GeoServer has been up to today only about data serving and map
rendering. The OGC WPS 1.0 implementation in the WPS community module
will let us venture into spatial data analysis.

Proposal
--------

This proposal involves:\
\* splitting the existing WPS community module in three sub modules,
wps-core, wps-ui and wps-sextante\
\* upgrading the current wps-core and wps-ui to extension

The module meets all the requirements to make it an extension:

-   It has a dedicated maintainer (Andrea Aime)
-   It maintains sufficient coverage, 46%
-   It has a several users expressing interest in the functionality it
    provides

Unlike other modules it still does not offer documentation, though it
has a handy demo tool to be WPS requests graphically.

Feedback
--------

Backwards Compatibility
-----------------------

This proposal is additive. No backwards compatibility issues involved.

Voting
------

Alessio Fabiani +1\
Simone Giannecchini +1\
Andrea Aime +1\
Chris Holmes (Chair) +1\
Jody Garnett +1\
Rob Atkinson +0\
Ben Caradoc-Davies +1\
Mark Leslie +1

Links
-----

[JIRA Task: split](http://jira.codehaus.org/browse/GEOS-4218) \
[JIRA Task: upgrade](http://jira.codehaus.org/browse/GEOS-4219) \
[Email Discussion|]\
[Wiki Page|]
