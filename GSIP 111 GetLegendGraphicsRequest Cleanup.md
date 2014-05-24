GSIP 111 GetLegendGraphicsRequest Cleanup
=========================================

Overview
--------

Replace HashMaps in GetLegendGraphicsRequest with a data structure

{toc:maxLevel=2}

#### Proposed By

Jody Garnett

#### Assigned to Release

The release that this proposal will be implemented for 2.6.

#### State

Choose one of: **Under Discussion**, In Progress, Completed, Rejected,
Deferred

Motivation
----------

In looking at pull request 400 (adding external graphics to
GetCapabilities and GetLegendGraphics) i.e. became obvious that more
state needed to be passed from the GetLegendGraphicKvpReader to
BufferedImageLegendGraphicBuilder.

Rather than add additional HashMaps I have collected what was already
there and cleaned it up. This results in an API change so a proposal is
required.

Proposal
--------

### API Change

Prior to this proposal GetLegendGraphicRequest data structure looks like
this:\

    class GetLegendGraphicsRequest {
      List<FeatureType> layers;
      List<Style> styles;
      List<String> rules;
      Map<Name,String> titles;
      Map<Name,String> legends; // pending

      // accessors
      List<FeatureType> getLayers();
      void setLayers( List<FeatureType> layers );
      List<Style> getStyles();
      void setStyles(List<Style> styles);
      void setStyle( Style style);
      ...
    }

After this proposal:\

    class GetLegendGraphicsRequest {
      public class LegendRequest {
        Name layerName;        
        FeatureType featureType;
        String styleName;
        String title;
        String rule;
        Style style;
        LegendInfo legendInfo;
        LayerInfo layerInfo;
        LayerGroupInfo layerGroupInfo;

        LegendRequest(); // placeholder used for style
        LegendRequest(Featuretype featureType );
        // accessors
      }

      List<LegendRequest> layers;

      // accessors
      List<LegendRequest> getLegends();
      void setStyle( Style style);

      // deprecated accessors
      List<FeatureType> getLayers();
      void setLayers( List<FeatureType> layers );
      List<Style> getStyles();
      void setStyles(List<Style> styles);
    }

#### Refactor

Introduction of this data structure results in both
GetLegendGraphicKvpReader and BufferedImageLegendGraphicBuilder being
easier to follow and document.

This is just an initial cleanup, there are opportunities for further
simplification not covered by this proposal.

Notes:\
\* Use of a placeholder LegendRequest provided to allow for
GetLegendGraphics code to preview Style\
\* Single “layer” methods, such as setStyle above, were marked as
unnecessary in the code. I am maintaining them as they are used in test
cases.\
\* The order in which GetLegendGraphicsRequest is filled in is
significant (layers must be created before styles and titles are set).
This is now made clear in javadocs.\
\* Experimented with using a LinkedHashMap<Name,LegendRequest> but code
inspection showed that this information was always accessed in order.

Feedback
--------

This section should contain feedback provided by PSC members who may
have a problem with the proposal.

Backwards Compatibility
-----------------------

Several accessors (for style, title and similar) are no longer used and
have been deprecated. Compatibility was maintained (now implemented in
terms of List<LegendRequest>).

Voting
------

Alessio Fabiani: \
Andrea Aime: \
Ben Caradoc Davies: +1\
Christian Mueller:\
Gabriel Roldan: +1\
Jody Garnett: +1\
Jukka Rahkonen: \
Justin Deoliveira:\
Phil Scadden: \
Simone Giannecchini: +0

Links
-----

-   [[https://github.com/geoserver/geoserver/pull/551](https://github.com/geoserver/geoserver/pull/551)]
    Revised GetCapabilities/GetLegendGraphics Pull Request
-   [Email
    Discussion](http://osdir.com/ml/geoserver-development-geospatial-java/2014-03/msg00518.html)
    GSIP 111 email discussion
-   [[http://jira.codehaus.org/browse/GEOS-6425](http://jira.codehaus.org/browse/GEOS-6425)]
    Allow ExternalGraphics reference in WMS GetCapabilities

Previous:

-   [[http://jira.codehaus.org/browse/GEOS-6245](http://jira.codehaus.org/browse/GEOS-6245)]
    Not reporting correct style width/height in GetCaps
-   [[https://github.com/geoserver/geoserver/pull/349](https://github.com/geoserver/geoserver/pull/349)]
    Initial GetCapabilities/ExternalGraphics Pull Request
-   [[https://github.com/geoserver/geoserver/pull/400](https://github.com/geoserver/geoserver/pull/400)]
    Revised GetCapabilities/ExternalGraphics Pull Request
-   [Email
    Discussion](http://osgeo-org.1560.x6.nabble.com/Style-with-pre-rendered-legend-td5090799.html)
    style with pre-rendered legend discussion

