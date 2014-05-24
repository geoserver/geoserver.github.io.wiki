GSIP 45 - Moving GeoServer model in a standalone module
=======================================================

Overview
--------

{excerpt}Moving the Geoserver catalog \\\*Info beans into a standalone
module.\
Removing methods and references from these beans referring to classes,
data and logic that would be useless in external applications that could
use the bean definitions but not share GeoServer internal data.\
{excerpt}\
{toc:maxLevel=2}

#### Proposed By

Emanuele Tajariol

#### Assigned to Release

Not assigned yet.

#### State

Under Writing, Under Discussion, In Progress, Completed, Rejected,
**Deferred**

This proposal never got off the ground, and internals have probably
changed enough that it should be reworked if the sentiment is desired.

{anchor:motivation}

Motivation
----------

At the moment, when an external app needs to exchange data with a
GeoServer instance (e.g.: via REST or by accessing a DB-based catalog),
it has to re-define its own set of beans representing *Store{*}s,
*Resource{*}s, *Style{*}s and so on.

It could be extremely handy if external applications could use the very
same \\\*Info beans used by GeoServer (both interfaces and related
implementations).

In the present architecture this cannot be accomplished without
importing in the external app all the catalog logic, that is useless
outside a complete GeoServer instance.

All in all, this refactoring will make clear the boundaries of metadata
objects, making the creation of modules for marshalling/umarshalling
them much simpler.

{anchor:proposal}

Proposal
--------

The idea has been presented in [this R’n’D
page](http://geoserver.org/display/GEOS/Resource+*Info+beans+refactoring":Resource)
\*Info beans refactoring .

#### Introduction

We have 2 main areas of concern while dealing with GeoServer objects:\
\* The **metadata** \\- called \\**Info inside GeoServer \
** The **data**: the real objects that GeoServer uses in its services
(e.g.: the style itself: Style class)

What we want to do is to isolate the **metadata** beans from the other
objects; that’s because an external app can only deal with this kind of
info about the GeoServer objects, while the data itself may be not
accessible at all to it.

#### Removing metadata-catalog relation

Most of the metadata objects keep a relation to the originating catalog.

e.g.:

&nbsp;&nbsp;&nbsp; in ResourceInfo:\
{code}\
void setCatalog ( Catalog catalog );\
Catalog getCatalog ();\
{code}\
Since a catalog object could not be properly handled outside a GS
instance, it should not be referenced by a refactored bean.

This means we need an alternative way to retrieve the current catalog.
Since the main Catalog implementations (a “raw” catalog and a secured
instance) are injected via Spring as singletons, we may just refer to
these global instances.

#### Removing metadata-data relation

Metadata classes also expose methods to retrieve the related data:\
e.g.:\
&nbsp;&nbsp;&nbsp; in StyleInfo:\
{code}\
Style getStyle () throws IOException;\
{code}\
&nbsp;&nbsp;&nbsp; in FeatureTypeInfo:\
{code}\
FeatureType getFeatureType () throws IOException;\
{code}\
The default implementations:\
{code}\
public Style getStyle () throws IOException {\
 return catalog.getResourcePool ().getStyle ( this );   \
}

public FeatureType getFeatureType () throws IOException {\
        return catalog.getResourcePool ().getFeatureType ( this );\
}\
{code}\
Here we should split the concept of a data loader from the metadata
itself. This split helps our refactoring, and underlines a clean
separation of concerns.

Instead of having something of this kind:\
{code}\
FeatureTypeInfo fti = …\
FeatureType ft = fti.getFeatureType ();\
{code}\
we’ll end up having:\
{code}\
ResourceLoader resourceLoader = …\
FeatureTypeInfo fti = …\
FeatureType ft = resourceLoader.load (fti);\
{code}\
Once these steps are done, the \\**Info and \\**InfoImpl classes can be
easily moved into another module.

{anchor:feedback}

Feedback
--------

{anchor:backwardscompatibility}

[Thread in Geoserver-devel: GSIP 45 - Moving GeoServer model in a
standalone
module](http://www.mail-archive.com/geoserver-devel@lists.sourceforge.net/msg09231.html)

Backwards Compatibility
-----------------------

getCatalog () and get{*}DATA*() will be removed from all the Info beans;
this implies a lot of GeoServer code will be updated following this
refactoring.

However, a complete patch will be provided in order to make GeoServer
and the extension modules build properly.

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

[R’n’D
page](http://geoserver.org/display/GEOS/Resource+*Info+beans+refactoring":Resource)
\*Info beans refactoring
