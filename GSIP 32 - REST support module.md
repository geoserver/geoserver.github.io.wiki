GSIP 32 - REST support module
=============================

Overview
--------

{excerpt}The creation of a new core module which contains support
classes for creating RESTful services in GeoServer.{excerpt}

[Motivation|\#motivation]\
[Proposal|\#proposal]\
[Backwards Compatability|\#backwardscompatibility]\
[Feedback|\#feedback]\
[Voting|\#voting]\
[Links|\#links]

#### Proposed By

Justin Deoliveira

#### Assigned to Release

1.7.3

#### State

Under Discussion, In Progress, Accepted, Rejected, Deferred,
**Completed**

{anchor:motivation}

Motivation
----------

As GeoServer moves beyond just an implementation of OGC services,
support for other types of service architectures is becoming
increasingly necessary. REST has become an increasingly popular service
trend not just in the geo world, but in the IT world itself.

{anchor:proposal}

Proposal
--------

The proposal is simply to upgrade the {{rest}} module from community to
core. The new module will serve a similar purpose as the {{ows}} module,
except it is intended for RESTful services rather than OGC services.

The module meets all the requirements for an upgrade. The module meets
the required test coverage. Documentation about the module available
[here](http://gridlock.openplans.org/geoserver/1.7.x/doc/developer/programming-guide/rest-services/index.html)
. \
Javadocs can be found
[here](http://gridlock.openplans.org/rest/apidocs/) .

{anchor:feedback}

Feedback
--------

{anchor:backwardscompatibility}

Backwards Compatibility
-----------------------

No backwards compatibility issues, this proposal is strictly additive.

{anchor:voting}

Voting
------

Andrea Aime: +1\
Alessio Fabiani: +1\
Justin Deoliveira: +1\
Jody Garnett: +1\
Saul Farber:\
Rob Atkinson:

{anchor:links}

Links
-----

[JIRA Task|]\
[Email Discussion|]\
[Documentation](http://gridlock.openplans.org/geoserver/1.7.x/doc/developer/programming-guide/rest-services/index.html)
