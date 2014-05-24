GSIP 28 - Subversion Reorganization
===================================

Overview
--------

{excerpt}Reorganizing the top level structure of branches in the svn
repository.{excerpt}

[Motivation|\#motivation]\
[Proposal|\#proposal]\
[Backwards Compatability|\#backwardscompatibility]\
[Feedback|\#feedback]\
[Voting|\#voting]\
[Links|\#links]

#### Proposed By

Justin Deoliveira

#### Assigned to Release

1.7.x, trunk

#### State

Completed.

{anchor:motivation}

Motivation
----------

There are currently a couple of issues with the structure of our svn
repository.

### Confusing Directory Names

The first issue is that some of the directory names are misleading.
Examine the current structure:\
{code}\
 geoserver/\
 configuration/\
 geoserver/\
{code}

The {{configuration}} directory is the directory that contains all the
well-known geoserver data directory configurations. The issues with this
is that those directories do not contain just configuration, but data as
well. A name that reflects this would be an improvement.

The {{geoserver}} directory is the root of the source tree. It should be
renamed to something that reflects that it contains source code.

### No Directory for Documentation

The title days it all. A place to store documentation that is versioned
is needed.

{anchor:proposal}

Proposal
--------

##### 1. Rename “configuration” to “data”.

The rationale behind “geoserver\_data” is twofold. It lets the person
know that this directory contains actual data, and better mirrors the
fact that it is the root of the “data” directory tree.

##### 2. Rename “geoserver” to “src”.

The name “source” is more indicative of the root of the source tree than
the name “geoserver”.

##### 3. Create a “doc” directory.

A tree is needed for documentation, namely the user guide and the
developer guide. Creating a directory named “documentation” with two
subdirectories named “user” and “developer”.

##### End Result

{code}\
geoserver/\
 data/\
 release/\
 citewfs–1.0/\
 …\
 doc/\
 developer/\
 user/\
 src/\
 main/\
 platform/\
 ows/\
 …\
{code}

{anchor:feedback}

Feedback
--------

{anchor:backwardscompatibility}

Backwards Compatibility
-----------------------

Not applicable.

{anchor:voting}

Voting
------

Andrea Aime: +1\
Alessio Fabiani:\
Justin Deoliveira: +1\
Jody Garnett:\
Saul Farber:\
Rob Atkinson:

{anchor:links}

Links
-----

[JIRA Task|]\
[Email Discussion|]\
[Wiki Page|]
