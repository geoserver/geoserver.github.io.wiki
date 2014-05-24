GSIP 41 - Promote perLayerSecurity UI to extension
==================================================

Overview
--------

{excerpt}Promote the web-security community module to an
extension.{excerpt}\
{toc:maxLevel=2}

#### Proposed By

[Francesco Izzi]

#### Assigned to Release

2.0.x

#### State

**Under Discussion**, In Progress, Completed, Rejected, Deferred

{anchor:motivation}

Motivation
----------

Security configuration at this time requires to manually edit the user,
layers and service properties file.\
This approach is enough boring for User, and sometimes difficult for an
inexperienced user.\
The idea is to configure the files through the user interface.

Promoting this module to extension would allow configure the GeoServer
security through the user interface for release as a GeoServer
extension.

{anchor:proposal}

Proposal
--------

-   Move the web-security community module to extension.

This actual implementation adds “security” entry in the GeoServer menu.

![image](securityMenu.jpg|align=center)

Below you will find screenshots for all possible actions.

**User List**: ![image](userListAndNewUser.jpg|align=center)

**Add new User**: ![image](addNewUser.jpg|align=center)

**Layer Rule List**: ![image](layerList.jpg|align=center)

**Add new layer rule**: ![image](newLayerRule.jpg|align=center)

**New Service Access Rule**:
![image](newServiceAccessRule.jpg|align=center)\
**Catalog Mode Management**: ![image](catalogMode.jpg|align=center)

##### Development State:

At this time all the security can be managed through the user interface.

{anchor:feedback}

Feedback
--------

This section should contain feedback provided by PSC members who may
have a problem with the proposal.

{anchor:backwardscompatibility}

Backwards Compatibility
-----------------------

This is consistent with GeoServer 2.0 trunk.

{anchor:voting}

Voting
------

Andrea Aime:\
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
