GSIP 113 - ResourceAccessManager to Build Security Filter
=========================================================

Overview
--------

{excerpt}Add methods to ResourceAccessManager and CatalogFilter to allow
them to build the filter currently built by SecureCatalogImpl.\
{excerpt}\
{toc:maxLevel=2}

#### Proposed By

Kevin Smith

#### Assigned to Release

2.6

#### State

Under Discussion

{anchor:motivation}

Motivation
----------

Catalog queries against large JDBCConfig backed catalogs can be severly
impacted by the presence of filters that are not “well known”. Moving
responsibility for building the security filter to the
ResourceAccessManager which determines which objects need to be
filtered, allows for well known filters to be used when it is possible
to do so.

{anchor:proposal}

Proposal
--------

The following method would be added to ResourceAccessManager

{code}\
Filter ResourceAccessManager.getSecurityFilter (Authentication user,
Class<? extends CatalogInfo\> clazz)\
{code}\
This would return a Filter which when applied to a CatalogInfo would
remove it if the getAccessLimits would have hidden it by returning an
AccessLimits that specified that the user can’t read it, and that
non-readable should be hidden.

SecureCatalogImpl can then use that filter rather than building one
which retreives the AccessLimits and checks whether it should hide the
object based on that.

CatalogFilterAccessManager bases its filtering on CatalogFilter
objects.&nbsp; Extending that interface in the same way would allow
CatalogFilterAccessManager to build well known filters if all of its
CatalogFilters produce well known filters.

{code}\
Filter CatalogFilter.getSecurityFilter (Class<? extends CatalogInfo\>
clazz)\
{code}\
{anchor:feedback}

Feedback
--------

This section should contain feedback provided by PSC members who may
have a problem with the proposal.

-   [email
    discussion](http://www.mail-archive.com/geoserver-devel@lists.sourceforge.net/msg24873.html)

Examples
--------

AllowAllResourceAccessManager which just allows access to everything
would have a getSecurityFilter like this

{code}\
public Filter getSecurityFilter (Authentication user, Class clazz) {\
    return Predicates.allowAll ();\
}\
{code}\
While WorkspaceCatalogFilter which hides one specific workspace might
have a getSecurityFilter like this:

{code}\
public Filter getSecurityFilter (Class clazz) {\
    if (WorkspaceInfo.class.isAssignableFrom (clazz)) {\
        return Predicates.not (Predicates.equals (“id”, workspace.getId
()));    } else {\
        return Predicates.not (Predicates.equals (“workspace.id”,
workspace.getId ()));    \
  }\
}\
{code}\
By implementing the methods on AbstractResourceAccessManager and
AbstractCatalog the “old way” any class extending them will be
automatically compatible, and if well known filters are only sometimes
possible, implementations can use the default as a fallback as in this
example from DataAccessManagerAdapter.\
{code}\
`SuppressWarnings("deprecation")
`Override\
public Filter getSecurityFilter (Authentication user, Class clazz) {\
 if (delegate.getMode ()==CatalogMode.CHALLENGE)\
    // If we’re in CHALLENGE mode, everything should be
visible           \
 return Predicates.acceptAll ();\
    else\
        return super.toFilter (user, clazz);\
}\
{code}\
{anchor:backwardscompatibility}

Backwards Compatibility
-----------------------

This adds new methods to interfaces used as public extension
points.&nbsp;&nbsp; GeoFence and GeoShield use these extension points.

{anchor:voting}

Voting
------

Alessio Fabiani: \\+1\
Andrea Aime: \\+1\
Ben Caradoc Davies:\
Christian Mueller:\
Gabriel Roldan: \\+1\
Jody Garnett: \\+1\
Jukka Rahkonen:\
Justin Deoliveira: +1\
Phil Scadden:\
Simone Giannecchini:

{anchor:links}

Links
-----

[GEOS–6430|[https://jira.codehaus.org/browse/GEOS-6430](https://jira.codehaus.org/browse/GEOS-6430)]\
[Email
Discussion](http://osgeo-org.1560.x6.nabble.com/Advertised-and-Security-filters-with-large-JDBCConfig-catalog-tt5128907.html)
