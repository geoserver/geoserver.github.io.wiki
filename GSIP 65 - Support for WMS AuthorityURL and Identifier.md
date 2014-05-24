GSIP 65 - Support for WMS AuthorityURL and Identifier
=====================================================

Overview
--------

{excerpt}Supporting publication of AuthorityURL and Identifier elements
in WMS GetCapbilities documents.{excerpt}

{toc:maxLevel=2}

#### Proposed By

Gabriel Roldan

#### Assigned to Release

2.1.x, trunk.

#### State

**Completed** on 2011~~10~~20. Work committed at r16457 on trunk and
r16458 on 2.1.x

{anchor:motivation}

Motivation
----------

The optional {{AuthorityURL}} and {{Identifier}} elements have been
defined by the WMS spec at least since
[WMSv1.1.1](http://cite.opengeospatial.org/OGCTestData/wms/1.1.1/spec/wms1.1.1.html#wmsops.getcapabilities.response.layer_properties.identifier_and_authorityurl)
. Now there are compelling reasons for GeoServer to support the
configuration and publication of both authority URLs and Identifiers on
a per-layer basis as well as for the root WMS Layer element, as it is a
must have for INSPIRE compliant “View Services”, although it is not
INSPIRE specific.

{anchor:proposal}

Proposal
--------

For the quick version see the current
[patch|https://github.com/groldan/geoserver–2.1.x/commit/8f30f4272cdec3591726e07899770476759370f1].

A WMS GetCapabilities document may contain multiple {{AuthorityURL}} and
{{Identifier}} elements at either the root {{Layer}} element or a
specific {{Layer}}.\
{code}\
<Layer>\

<Title>
GeoServer Web Map Service

</Title>
…\
 <BoundingBox .../>\
 <AuthorityURL name="Root auth 1">\
 <OnlineResource xlink:href="http://geoserver.org"/>\
 </AuthorityURL>\
 <AuthorityURL name="Root auth 2">\
 <OnlineResource xlink:href="http://some.authority.org"/>\
 </AuthorityURL>\
 <Identifier authority="Root auth 1">Root ID 1</Identifier>\
 <Identifier authority="Root auth 2">Root ID 2</Identifier>\
 <Layer queryable="1">\
 <Name>nurc:Arc*Sample</Name>\
 …\
 <BoundingBox .../>\
 <AuthorityURL name="layer specific auth 1">\
 <OnlineResource xlink:href="http://geoserver.org/arcsample"/>\
 </AuthorityURL>\
 <AuthorityURL name="layer specific auth 2">\
 <OnlineResource xlink:href="http://geoserver.org/nurc"/>\
 </AuthorityURL>\
 <Identifier authority="Root auth 1">layer*id*1</Identifier>\

<Identifier authority="layer specific auth 1">layer*specific*id*1</Identifier>\

<Identifier authority="layer specific auth 2">layer*specific*id\_2</Identifier>\

<Style>
…\
{code}

In order to support this, the
[AuthorityURLInfo|[https://github.com/groldan/geoserver-2.1.x/blob/GEOS-4491/main/src/main/java/org/geoserver/catalog/AuthorityURLInfo.java](https://github.com/groldan/geoserver-2.1.x/blob/GEOS-4491/main/src/main/java/org/geoserver/catalog/AuthorityURLInfo.java)]
and
[LayerIdentifierInfo|[https://github.com/groldan/geoserver-2.1.x/blob/GEOS-4491/main/src/main/java/org/geoserver/catalog/LayerIdentifierInfo.java](https://github.com/groldan/geoserver-2.1.x/blob/GEOS-4491/main/src/main/java/org/geoserver/catalog/LayerIdentifierInfo.java)]
interfaces are proposed as value objects:\
{code}\
public interface AuthorityURLInfo extends Serializable {\
 public String getName ();\
 public void setName (String name);\
 public String getHref ();\
 public void setHref (String href);\
}

public interface LayerIdentifierInfo extends Serializable {\
 public String getAuthority ();\
 public void setAuthority (String authorityName);\
 public String getIdentifier ();\
 public void setIdentifier (String identifier);\
}\
{code}

As well as the corresponding properties in {{LayerInfo}} and
{{LayerGroupInfo}}:\
{code}\
public interface LayerInfo extends CatalogInfo {\
….\
 /**\*\
** `return the list of this layer's authority URLs
     */
    List<AuthorityURLInfo> getAuthorityURLs();

    /**
     * `return the list of this layer’s identifiers\
 \*/\
 List<LayerIdentifierInfo> getIdentifiers ();\
}

public interface LayerGroupInfo extends CatalogInfo {\
….\
 /**\*\
** `return the list of this layer's authority URLs
     */
    List<AuthorityURLInfo> getAuthorityURLs();

    /**
     * `return the list of this layer’s identifiers\
 \*/\
 List<LayerIdentifierInfo> getIdentifiers ();\
}\
{code}

And in order to support the definition of WMS root layer’s authority
URLs and Identifiers, the addition of the following properties to the
{{WMSInfo}} interface:\
{code}\
public interface WMSInfo extends ServiceInfo {\
…\
 /**\*\
** Defines the list of authority URLs for the root WMS layer\
 \* \
 \* `return the list of WMS root layer's authority URLs
     */
    List<AuthorityURLInfo> getAuthorityURLs();

    /**
     * `return the list of identifiers for the WMS root layer\
 **/\
 List<LayerIdentifierInfo> getIdentifiers \
**
[LayerIdentifierInfoListConverter|[https://github.com/groldan/geoserver-2.1.x/blob/GEOS-4491/main/src/main/java/org/geoserver/config/util/LayerIdentifierInfoListConverter.java](https://github.com/groldan/geoserver-2.1.x/blob/GEOS-4491/main/src/main/java/org/geoserver/config/util/LayerIdentifierInfoListConverter.java)]
([Tests|https://github.com/groldan/geoserver~~2.1.x/blob/GEOS~~4491/main/src/test/java/org/geoserver/config/util/LayerIdentifierInfoListConverterTest.java])

And they’re used by the XStream converters so that the transient lists
are populated when the config is loaded and serialized to the metadata
map when the config is saved, like in:\
{code}\
 /**\*\
** Converter for layer groups.\
 \*/\
 class LayerGroupInfoConverter extends AbstractReflectionConverter {

public LayerGroupInfoConverter () {\
 super ( LayerGroupInfo.class );\
 }

`Override
        public Object doUnmarshal(Object result, HierarchicalStreamReader reader,
                UnmarshallingContext context) {

            LayerGroupInfoImpl lgi = (LayerGroupInfoImpl) super
                    .doUnmarshal(result, reader, context);
            MetadataMap metadata = lgi.getMetadata();
            if (lgi.getAuthorityURLs() == null && metadata != null) {
                String serialized = metadata.get("authorityURLs", String.class);
                List<AuthorityURLInfo> authorities;
                if (serialized == null) {
                    authorities = new ArrayList<AuthorityURLInfo>(1);
                } else {
                    authorities = AuthorityURLInfoInfoListConverter.fromString(serialized);
                }
                lgi.setAuthorityURLs(authorities);
            }
            if (lgi.getIdentifiers() == null && metadata != null) {
                String serialized = metadata.get("identifiers", String.class);
                List<LayerIdentifierInfo> identifiers;
                if (serialized == null) {
                    identifiers = new ArrayList<LayerIdentifierInfo>(1);
                } else {
                    identifiers = LayerIdentifierInfoListConverter.fromString(serialized);
                }
                lgi.setIdentifiers(identifiers);
            }
            return lgi;
        }

        `Override\
 protected void doMarshal (Object source, HierarchicalStreamWriter
writer,\
 MarshallingContext context) {

LayerGroupInfo l = (LayerGroupInfo) source;

{\
 String authUrlsSerializedForm =
AuthorityURLInfoInfoListConverter.toString (l\
 .getAuthorityURLs ());\
 if (null != authUrlsSerializedForm) {\
 l.getMetadata ().put (“authorityURLs”, authUrlsSerializedForm);\
 }\
 }

{\
 String identifiersSerializedForm =
LayerIdentifierInfoListConverter.toString (l\
 .getIdentifiers ());\
 if (null != identifiersSerializedForm) {\
 l.getMetadata ().put (“identifiers”, identifiersSerializedForm);\
 }\
 }

super.doMarshal (source, writer, context);\
 }\
 }\
{code}

Forward Compatibility
---------------------

An alternative for forwards compatibility (in case somewhat uses a data
directory on the 2.1.x series that has previously been used on a 2.2.x+
series) would be to instead of having the actual lists of auth urls and
identifiers be transient in Layer/GroupInfoImpl and WMSInfoImpl, let
them be non transient (serializable), but instrument the appropriate
XStream converters to save the lists in the 2.1.x serialized form, while
being able of reading the 2.2.x serialized form.

For instance, some pseudocode:\
{code}\
 /**\*\
** Converter for layers.\
 \*/\
 class LayerInfoConverter extends AbstractReflectionConverter {\
 public LayerInfoConverter () {\
 super ( LayerInfo.class );\
 }

@Override\
 protected void doMarshal (Object source, HierarchicalStreamWriter
writer,\
 MarshallingContext context) {\
 …\
 // backup the lists of (non-transient) auth and identifiers to be\
 // restored after serialization\
 List<AuthorityURLInfo> authorityURLs = l.getAuthorityURLs ();\
 List<LayerIdentifierInfo> identifiers = l.getIdentifiers ();\
 try{\
 // set them to null to be ignored\
 ((LayerInfoImpl)l).setAuthorityURLs (null);\
 ((LayerInfoImpl)l).setIdentifiers (null);

// do marshaling with auth urls and identifiers in the metadata map\
 String authUrlsSerializedForm = … \
 if (null != authUrlsSerializedForm) {\
 l.getMetadata ().put (“authorityURLs”, authUrlsSerializedForm);\
 }\
 String identifiersSerializedForm = …\
 if (null != identifiersSerializedForm) {\
 l.getMetadata ().put (“identifiers”, identifiersSerializedForm);\
 }

super.doMarshal (source, writer, context);\
 }finally{\
 // restore the state of the non transient auth urls\
 // and identifiers after serialization\
 ((LayerInfoImpl)l).setAuthorityURLs (authorityURLs);\
 ((LayerInfoImpl)l).setIdentifiers (identifiers);\
 }\
 }\
 }\
{code}

This approach to forwards compatibility has been proved and works, but
I’m not sure if it goes too much against common practice, the complexity
added is not worth the benefit, or we just don’t want to do that kind of
forward compatibility support. Feedback required.

{anchor:feedback}

Feedback
--------

With regard to the “Forward compatibility” proposal above, jdeolive said
“*Interesting approach… Obviously being forward compatible would be
great… but I wonder if we will start getting into revision hell… since
various changes will only be forward compatible after a paritcular
revision. Whereas our backward compatibility story is pretty clear.*”,
which is a fair and shared concern, so we’re not going for it as of this
proposal, but will keep in mind the approach in the event it is needed
in the future.

{anchor:voting}

Voting
------

Andrea Aime: +1\
Alessio Fabiani: +1\
Ben Caradoc Davies: +1\
Gabriel Roldan: +1\
Justin Deoliveira: +1\
Jody Garnett: \
Mark Leslie: \
Simone Giannecchini: \
{anchor:links}

Links
-----

[JIRA Task](http://jira.codehaus.org/browse/GEOS-4491) \
[Email Discussion|]\
[Wiki Page|]
