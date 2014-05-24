GSIP 17 - Community module handling
===================================

Overview
--------

Have a set of procedure to manage contributed code, allow version
access, provide a path for inclusion in the standard distribution.

#### Proposed By

[Andrea Aime|Andrea Aime

#### Proposal Type

Guideline and project governance procedures

#### Assigned to release

1.6.0

#### State

{color:gray} being discussed, in progress, complete,{color}
**rejected**{color:gray}, deferred{color}

This proposal has been incorporated into [GSIP 22 - Community Modules].

#### Links

JIRA task: TBD

Email discussion:\
\* [Initial geoserver-devel
thread](http://www.nabble.com/Community-modules-handling-tf4816290.html)

#### Voting History

Chris Holmes \
Justin Deoliveira\
Jody Garnett\
Alessio Fabiani\
Rob Atkinson\
Andrea Aime\
Gabriel Roldan

Motivations
-----------

The GeoServer community is growing and contribution from outside of the
core development team are becoming more frequent.\
Like GeoTools, we should have a formal way to handle community modules
that strikes a good balance between the will of being open to the world
and the need to keep version control access controlled and code quality
acceptable. For reference, here is the GeoTools way to [create a new
module|GEOT:Creating your own Module].

Proposal
--------

Creating a new module in the community section should follow the
following procedure:\
\* e-mail the developer list, talking about the module intent and status
(may or may not be already coded)\
\* create a wiki page describing the design and functionality of the
proposed module, attach eventual initial source code contribution for
evaluation, and notify the developer list about the new wiki page\
\* read, understand and accept the developer guide\
\* get a positive vote from at least one PSC member, and no negative
votes. In case of negative vote, the module proposer should try to
address the concerns expressed, if this is not possible the inclusion
vote becomes a standard PSC vote (usual procedure there).\
\* once given svn access, a new module in the community section shall be
created. The new contributor shall limit himself to commits in his own
module, failure to comply with this requirement will be addressed by the
PSC and svn access may be temporarily or definitively suspended.\
\* If the new module is meant to become a part of the standard GeoServer
distribution the following extra steps must be followed:\
 \* the mantainer shall sign a [CLA|GSIP 15 - Contributor Agreements and
Supporting Documentation]\
 \* the PSC should express a positive vote on the module inclusion

Implementation
--------------

Create a wiki page in the developer’s guide detailing this process.

#### Backwards compatibility issues

None.

Risks
-----

None found so far.

Participants
------------

[Andrea Aime|Andrea Aime
