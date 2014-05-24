GSIP 52 - Refactor out DAO for Catalog and Configuration
========================================================

Overview
--------

{excerpt}Creating a DAO interface for Catalog and Configuration
interfaces.{excerpt}

{toc:maxLevel=2}

#### Proposed By

Justin Deoliveira

#### Assigned to Release

2.1-beta2

#### State

Under Discussion, In Progress, **Completed**, Rejected, Deferred

{anchor:motivation}

Motivation
----------

The idea is to be able to support different backend storage formats for
the catalog and configuration. The current in memory implementation has
a number of drawbacks. The most notable being that it is memory bound
which means it can not scale up to many many layers.

Currently the Catalog and GeoServer interfaces encapsulate everything
from data access, events, and validation. Factoring out dao interfaces
for only data access make it easier for new implementations to come
forth, and reduce logic and duplication between different backend
implementations.

{anchor:proposal}

Proposal
--------

The idea is to create two new interfaces called CatalogDAO and
GeosrverDAO. Which will emcompass all data access operations for the
Catalog and GeoServer interfaces respectively.

The proposed new interfaces can be found here:

\*
[CatalogDAO](http://github.com/jdeolive/geoserver/blob/catalog_dao/main/src/main/java/org/geoserver/catalog/CatalogDAO.java)
\
 \*
[GeoServerDAO](http://github.com/jdeolive/geoserver/blob/catalog_dao/main/src/main/java/org/geoserver/config/GeoServerDAO.java)

With these two interfaces the next step is to factor out code from the
current CatalogImpl and GeoServerImpl implementations into two default
dao implementations.

\*
[DefaultCatalogDAO](http://github.com/jdeolive/geoserver/blob/catalog_dao/main/src/main/java/org/geoserver/catalog/impl/DefaultCatalogDAO.java)
\
 \*
[DefaultGeoServerDAO](http://github.com/jdeolive/geoserver/blob/catalog_dao/main/src/main/java/org/geoserver/config/DefaultGeoServerDAO.java)
\
 \*
[CatalogImpl](http://github.com/jdeolive/geoserver/blob/catalog_dao/main/src/main/java/org/geoserver/catalog/impl/CatalogImpl.java)
\
 \*
[GeoServerImpl](http://github.com/jdeolive/geoserver/blob/catalog_dao/main/src/main/java/org/geoserver/config/impl/GeoServerImpl.java)

The entire patch can be found on
[github](http://github.com/jdeolive/geoserver/tree/catalog_dao) .

{anchor:feedback}

Feedback
--------

{anchor:backwardscompatibility}

Backwards Compatibility
-----------------------

The existing Catalog and GeoServer will remain the same. The refactor
will be 100% backwards compatible.

{anchor:voting}

Voting
------

Andrea Aime: +1\
Alessio Fabiani: +1\
Simone Giannecchini: +0\
Ben Caradoc Davies:\
Jody Garnett: +1\
Mark Leslie: +1\
Rob Atkinson: +0

{anchor:links}

Links
-----

[JIRA Task](http://jira.codehaus.org/browse/GEOS-3806) \
[Email Discussion|]\
[Wiki Page](http://geoserver.org/pages/viewpage.action?pageId=22708796)
