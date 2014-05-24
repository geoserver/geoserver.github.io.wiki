GSIP 99 - Promote CSW Module to Extensions
==========================================

Overview
--------

{excerpt}Promote CSW Module to Extensions.\
{excerpt}\
{toc:maxLevel=2}

#### Proposed By

Niels Charlier

#### Assigned to Release

2.4.x

#### State

Choose one of: **Under Discussion**, In Progress, Completed, Rejected,
Deferred

{anchor:motivation}

Motivation
----------

There is a strong demand for CSW support inside GeoServer without the
need for GeoNetwork or another tool. The new CSW module provides support
for the most basic CSW requests (GetRecords etc..), is very flexible in
use and configuration and has proven to be stable and pass the cite
tests. It would be an important improvement for GeoServer to get this
module officially supported.

{anchor:proposal}

Proposal
--------

The csw modules (api, core and simple-store) must simply be moved from
community to extensions.

The plugin building configuration must be updated.

{anchor:feedback}

Feedback
--------

{anchor:backwardscompatibility}

Backwards Compatibility
-----------------------

There are no backwards compatibility issues.

{anchor:voting}

Voting
------

Alessio Fabiani: \\+1\
Andrea Aime: \\+1\
Ben Caradoc Davies: \\+1\
Christian Mueller:\
Gabriel Roldan:\
Jody Garnett: \\+1\
Jukka Rahkonen: \\+1\
Justin Deoliveira: \\+1\
Phil Scadden: \\+1\
Simone Giannecchini: \\+0

{anchor:links}

Links
-----

[[http://docs.geoserver.org/latest/en/user/community/csw/index.html](http://docs.geoserver.org/latest/en/user/community/csw/index.html)]
