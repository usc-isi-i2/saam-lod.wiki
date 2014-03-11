### Sample Data

```
ConstituentID,FileName,	MediaView,PrimaryDisplay,PublicCaption,	ObjectNumber,ObjectID
52,"portrait_image_113717.jpg","Luce",0,"National Portrait Gallery, Smithsonian Institution",null,null
52,"1966.64.1_1a.jpg","Permanent Collection",1,"Ivan Albright, <i>Self Portrait  55 East Division Street</i>, 1948, lithograph on paper, Smithsonian American Art Museum,Museum purchase 1966.64.1.","1966.64.1",219
```

ConstituentID | FileName | MediaView | PrimaryDisplay | PublicCaption | ObjectNumber | ObjectID | 
--- | --- | --- | --- | --- | --- | --- |
52 | portrait_image_113717.jpg" | Luce | 0 | National Portrait Gallery, Smithsonian Institution | null | null
52 | 1966.64.1_1a.jpg | Permanent Collection | 1 | Ivan Albright, <i>Self Portrait  55 East Division Street</i>, 1948, lithograph on paper, Smithsonian American Art Museum,Museum purchase 1966.64.1. | 1966.64.1 | 219 |

Note: This table includes all artists images displayed on artist biography pages.
___


### Model Screenshot
[Click here to view the model screenshot](https://github.com/InformationIntegrationGroup/saam-lod/blob/master/crm-models/sreenshot/WebArtistBioImages-jane.png)

### Semantic Types
#### PersonInstitution_URI
*PyTransform* 
```
return "person-institution/"+getValue("ConstituentID")
```
*Mapping* `classLink` of `E21_Person1`

#### PersonImage_URI
*PyTransform* 
```
media=getValue("MediaView")
if len(getValue("FileName"))>1 and media.find("Collection")>=0:
    direct=getValue("ObjectNumber")[0:4]
    url="http://americanart.si.edu/images/"+direct+"/"+getValue("FileName")
if len(getValue("FileName"))>1 and media.find("Juley")>=0:
    url="http://americanart.si.edu/images/JuleyBio/"+getValue("FileName")
if len(getValue("FileName"))>1 and media.find("Luce")>=0:
    url="http://americanart.si.edu/images/luce/artists/"+getValue("FileName")
return url
```
*Mapping* `classLink` of `E38_Image1`

Note:It is the real location of a image. There are three different types of the media view. And their location are different.


#### MainPersonImage_URI
*PyTransform* 
```
if getValue("PrimaryDisplay").find("1")>=0:
    return getValue("PersonImage_URI")
else:
    return ""

```
*Mapping* `classLink` of `E38_Image2`

Note: PrimaryDisplay=1 Image will display first if more than one image.

#### FileName_URI
*PyTransform* 
```
return getValue("PersonInstitution_URI")+"/images/filename"

```
*Mapping* `classLink` of `E75_Conceptual_Object_Appellation1`

#### MediaView_URI
*PyTransform* 
```
type=getValue("MediaView").replace(" ","-")
return "thesauri/mediaview/"+type
```
*Mapping* `classLink` of `E55_Type1`

#### Object_URI
*PyTransform* 
```
if(len(getValue("ObjectNumber"))>1):
    return "object/"+getValue("ObjectNumber")
else:
    return ""   
```
*Mapping* `classLink` of `E22_Man-Made_Object1`



### Thesauri
#### MediaView
*Definition Example*
```
    <crm:E55_Type rdf:about="http://collection.americanart.si.edu/id/thesauri/mediaview/Permanent-Collection">
         <rdf:type rdf:resource="http://www.w3.org/2004/02/skos/core#Concept"/>
         <skos:inScheme rdf:resource="http://collection.americanart.si.edu/id/thesauri/meidaview"/>
         <skos:prefLabel>Permanent Collection </skos:prefLabel>
     </crm:E55_Type> 
```

*Distinct Values*
```
Juley
Luce
Permanent Collection
```

### Object Properties

Source `E21_Person1` property  ` PE_has_main_representation`  target `E38_Image2`

Source `E21_Person1` property  `P138i_has_representation`  target ` E38_Image1`

Source `E38_Image1` property  `P2_has_type`  target `E55_Type1`

Source `E38_Image1` property  `P2_has_type`  target `E22_Man-Made_Object1`

Source `E38_Image1` property  `P3_has_note`  target `column "PublicCaption"`

Source `E38_Image1` property  `P1_is_identified_by`  target `E75_Conceptual_Object_Appellation1`

Source `E75_Conceptual_Object_Appellation1` property  `rdfs:label `  target `column “FileName”` 

### SAAM Ontology

#### PE_has_main_representation
```
    <owl:ObjectProperty rdf:about="http://collection.americanart.si.edu/id/ontologies#PE_has_main_representation">
        <rdfs:domain rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E21_Person"/>
        <rdfs:range rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E38_Image"/>
        <rdfs:subPropertyOf rdf:resource="http://www.cidoc-crm.org/cidoc-crm#P138i_has_representation"/>
        <rdfs:label>has main representation</rdfs:label>
        <rdfs:comment>The primary image of an artist,which will display first if more than one image.</rdfs:comment>
    </owl:ObjectProperty>
```

### RDF Example
```
<http://americanart.si.edu/images/luce/artists/aarons_george.jpg> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E38_Image> .
<person-institution/2/images/filename> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E75_Conceptual_Object_Appellation> .
<http://americanart.si.edu/images/luce/artists/aarons_george.jpg> <http://www.cidoc-crm.org/cidoc-crm/P1_is_identified_by> <person-institution/2/images/filename> .
<thesauri/mediaview/Luce> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E55_Type> .
<http://americanart.si.edu/images/luce/artists/aarons_george.jpg> <http://www.cidoc-crm.org/cidoc-crm/P2_has_type> <thesauri/mediaview/Luce> .
<http://americanart.si.edu/images/luce/artists/aarons_george.jpg> <http://www.cidoc-crm.org/cidoc-crm/P3_has_note> "George Aarons Archive, Courtesy the North Shore Arts Association." .
<person-institution/2> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E21_Person> .
<person-institution/2> <http://collection.americanart.si.edu/id/ontologies#PE_has_main_representation> <http://americanart.si.edu/images/luce/artists/aarons_george.jpg> .
<person-institution/2> <http://www.cidoc-crm.org/cidoc-crm/P138i_has_representation> <http://americanart.si.edu/images/luce/artists/aarons_george.jpg> .
<person-institution/2/images/filename> <http://www.w3.org/2000/01/rdf-schema#label> "aarons_george.jpg" .
```
