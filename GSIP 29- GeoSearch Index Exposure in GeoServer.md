GSIP 29- GeoSearch Index Exposure in GeoServer
==============================================

Overview
--------

{excerpt}Augment GeoServer’s exposure in Google’s GeoSearch by providing
a nice summary page for layers.{excerpt}\
[Motivation|\#motivation]\
[Proposal|\#proposal]\
[Backwards Compatability|\#backwardscompatibility]\
[Feedback|\#feedback]\
[Voting|\#voting]\
[Links|\#links]

#### Proposed By

Saul Farber

#### Assigned to Release

1.7.2

#### State

Completed

{anchor:motivation}

Motivation
----------

Google’s GeoSearch facilities allow webmasters to have their own data
show up in search results on Google Maps. By using the sitemap
generation facilities in GeoWebCache, GeoServer administrators can
easily have GeoServer data indexed.&nbsp; This module enhances those
search results by linking to a friendly summary page for the layer,
rather than sending users straight to GeoServer’s KML output.&nbsp;

{anchor:proposal}

Proposal
--------

There are a few steps needed to get this functionality ready for
release:\
\* Restructure the existing functionality to produce sitemaps according
to the following URL scheme:\
**\* rest/geosearch/\\/\\.kml a geosearch optimized version of the
feature, i.e. just a single point\
**\* rest/geosearch/\\{layer\\}/sitemap.xml a sitemap index linking to
more sitemaps (50 000 placemarks per sitemap file)\
**\* rest/geosearch/\\/sitemap1.xml etc., these link to the actual
features mentioned above\
**\* rest/geosearch/\\{layer\\}/\\{feature id\\}.html a HTML page
describing the feature, mostly to link forward\
**\* rest/geosearch/\\/\\\_goto.kml a KML document described below,
links into the hierarchy\
** Document the new behavior in the user guide, building on the existing
[GEOS:GeoSearch Module]page\
\* Ensure test coverage is not reduced by the refactoring.

After that, all that is needed is to move the geosearch and rest modules
to core for the 1.7.2 release.

{anchor:feedback}

Feedback
--------

This section should contain feedback provided by PSC members who may
have a problem with the proposal.

### Concerns

Jdeolive: In terms of the code base what does this entail? Moving rest
and geosearch modules to core?

&nbsp;The geosearch module depends on the rest module, so both need to
be available, yes.\
\\\\

Jdeolive: What is the current test coverage of those modules?

&nbsp;rest: 46%

&nbsp;geosearch: 49%

{anchor:backwardscompatibility}

Backwards Compatibility
-----------------------

State here any backwards compatibility issues.

{anchor:voting}

Voting
------

Andrea Aime: +1\
Alessio Fabiani: \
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
