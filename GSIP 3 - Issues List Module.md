GSIP 3 - Issues List Module
===========================

Overview
--------

**Adding a module to provide an “Issues List” client service**

#### Proposed By

Richard Gould\
Cory Horner\
Jody Garnett

#### Proposal Type

New Module Request

#### Assigned to release

Not intended for a GeoServer release (ie this is a community module),
results in a dependency available for community projects.

#### State

Withdrawn - was decided a GSIP was not needed for a new module request.

#### Links

-   [IIssuesList](http://udig.refractions.net/docs/api-udig/net/refractions/udig/project/ui/issues/IIssuesList.html)

JIRA task:

Email discussion:

Other wiki discussions:

Motivations
-----------

Client applications have a need to share “issues”. Such applications
would request a list from GeoServer for resolution by the user. This
resembles a bug tracker with the key addition that issues will usually
reference a feature or geometry. More serious applications will make use
of a workflow system (say JBoss) also resulting in a list of issues.
This API will allow

Examples of an issue:\
\* WFS feature validation error\
\* workflow task

Proposal
--------

Much like the
[preferences](http://svn.codehaus.org/geoserver/trunk/community/preferences/)
module, the issues list module will take advantage of hibernate to back
entries onto a database. Also similar to the preference module the
resulting module will make available an API.

The IssuesAPI will be available:\
- via SpringRemoting for client applications\
- as a Bean for use in Spring wiring for other modules to use

Care will be taken during the construction of this API to allow for
Issues to be retrived at two levels of granularity.\
- As an Issue List where isssues relationships are not fully explorered\
- On a per Issue basis, with all relationships resolved

Implementation
--------------

The interface is subject to change; the initial cut is:

### Issue List

This interface forms the API used by other GeoServer modules, and will
be made available to client applications\
via spring remoting.\

    interface IssueList 
      Set<String> getGroups()

      /** Shallow Issues, ie name, id, bounds, but not details like feature */
      List<Issue> getIssues(String groupId)

      /** Complete Issue, suitable for editing */
      Issue getIssue(String issueId)  
    }

The uDig
[IIssuesList](http://udig.refractions.net/docs/api-udig/net/refractions/udig/project/ui/issues/IIssuesList.html)
class provides some inspiration for this interface.

### Issue

This class is based on the uDig Issue Model (and may be one in the
same). Additional information may be required as we\
make use of a JBoss workflow implementation. At the very least a memento
construct should be available for both the client and\
server side processes to store state associated with the issue (in an
opaque fashion).\

    interface Issue {
      String getId()
      String getDescription()
      void setDescription()
      String getProperty(String key)
      void setProperty(String key, String value)
      Resolution getResolution()
      void setResolution(Resolution resolution)
      ? getBounds()
      ? getFeature()
      ...

### Resolution

    interface Resolution {
    }

Participants
------------

-   Pablo Casado (Bluesphere/SENS)
-   Richard Gould
-   Cory Horner

