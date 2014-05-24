GSIP 78 - Switching to Git
==========================

Overview
--------

{excerpt}Switching the version control system from Subversion to
Git.{excerpt}

{toc:maxLevel=2}

#### Proposed By

Justin Deoliveira

#### Assigned to Release

2.2

#### State

**Under Discussion**, In Progress, Completed, Rejected, Deferred

{anchor:motivation}

Motivation
----------

Primary motivators for moving to git are:

-   Most active developers already use git for local development, svn
    has become just a file server
-   A recent poll showed majority of developers/users would favore a
    switch to git
-   Git has emerged as a pretty clear frontrunner in terms of version
    control systems
-   GeoTools has already switched
-   Github is awesome!

The list goes on. Essentially exactly the same motivation for the
[GeoTools
switch](http://docs.codehaus.org/display/GEOTOOLS/Transition+to+GitHub)
.

{anchor:proposal}

Proposal
--------

Making the switch boils down to the following tasks.

### Update developer documentation

First cut done.

-   [https://github.com/jdeolive/geoserver/blob/gitdoc/doc/en/developer/source/source.rst](https://github.com/jdeolive/geoserver/blob/gitdoc/doc/en/developer/source/source.rst)
-   [https://github.com/jdeolive/geoserver/blob/gitdoc/doc/en/developer/source/tools.rst](https://github.com/jdeolive/geoserver/blob/gitdoc/doc/en/developer/source/tools.rst)
-   [https://github.com/jdeolive/geoserver/blob/gitdoc/doc/en/developer/source/policies/comitting.rst](https://github.com/jdeolive/geoserver/blob/gitdoc/doc/en/developer/source/policies/comitting.rst)

### Setup GitHub organization / repo

Done. Been functioning for a while now.

[https://github.com/geoserver/geoserver](https://github.com/geoserver/geoserver)/

### Gather up committer github account names and add them to the geoserver organization.

In progress.

### Shut off Subversion access

[http://jira.codehaus.org/browse/HAUS-2239](http://jira.codehaus.org/browse/HAUS-2239)

### Switch over build server

Done.

### Update automated release scripts

To be done.

{anchor:feedback}

Feedback
--------

{anchor:backwardscompatibility}

Backwards Compatibility
-----------------------

State here any backwards compatibility issues.

{anchor:voting}

Voting
------

Andrea Aime: +1\
Alessio Fabiani: +1\
Ben Caradoc Davies: +1\
Gabriel Roldan: +1\
Justin Deoliveira: +1\
Jody Garnett: +1\
Mark Leslie:\
Rob Atkinson:\
Simone Giannecchini: +1

{anchor:links}

Links
-----

[JIRA
Task|[https://jira.codehaus.org/browse/GEOS-5200](https://jira.codehaus.org/browse/GEOS-5200)]\
[Email Discussion|]\
[Wiki Page|]
