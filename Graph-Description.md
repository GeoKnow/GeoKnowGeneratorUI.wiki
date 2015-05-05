The Graph creation on the Generaotr follow the [SPARQL Service Description](http://www.w3.org/TR/sparql11-service-description/#example-turtle) concept to describe graphs:

As you may see this in this [configuration file of the system graphs](
https://github.com/GeoKnow/GeoKnowGeneratorUI/blob/master/src/main/resources/framework-system-graphs.ttl)

The following table describes the essential properties of a graph:

<table>
<tr><td>:default-dataset </td><td> sd:namedGraph	</td><td> :ourGraph.</td></tr>
<tr><td rowspan="6">:ourGraph</td><td> a</td><td> sd:NamedGraph;</td></tr>
<tr><td> sd:name</td><td> :ourGraph;</td></tr>
<tr><td> acl:owner</td><td> :le_me;</td></tr>
<tr><td> ontos:access</td><td> [a acl:Authorization; acl:mode acl:Read; acl:owner ...]</td></tr>
<tr><td> ontos:access</td><td> [a acl:Authorization; acl:mode acl:Write; acl:owner ...]</td></tr>
<tr><td> sd:graph</td><td> :ourGraphGraph.</td></tr>
<tr><td rowspan="5"> :ourGraphGraph </td><td> a</td><td> sd:Graph;</td></tr>
<tr><td> rdfs:label</td><td> “our graph”;</td></tr>
<tr><td> dc:created</td><td> “yyyy-mm-ddThh:mm:ss”;</td></tr>
<tr><td> dc:modified</td><td> “yyyy-mm-ddThh:mm:ss”.</td></tr>
<tr><td> void:triples</td><td> "100".</td></tr>
</table>