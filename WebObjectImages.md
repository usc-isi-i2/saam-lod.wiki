### Sample Data

```
ObjectID,ObjectNumber,ObjRightsType,RenditionNumber,Rank,PrimaryDisplay,MediaType,FileName
11083,"1879.1","Unrestricted (Public Domain)","1879.1_1",1,1,"Digital Image - from CT","1879.1_1a.jpg"
21145,"1882.1.7","Unrestricted (Public Domain)","1882.1.7_1",1,1,"Digital Image - from CT","1882.1.7_1a.jpg"
```
ObjectID | ObjectNumber | ObjRightsType | RenditionNumber | Rank | PrimaryDisplay | MediaType | FileName
--- | --- | --- | --- |--- | --- | --- | --- |
11083 | 1879.1 | Unrestricted (Public Domain) | 1879.1_1 | 1 | 1 | Digital Image - from CT | 1879.1_1a.jpg
21145 | 1882.1.7 | Unrestricted (Public Domain) | 1882.1.7_1 | 1 | 1 | Digital Image - from CT | 1882.1.7_1a.jpg |

Note: 
* Display images if (Rank=1 and PrimaryDisplay=1 and (ObjrightsType is not Restricted(see File)). We insert a column "ImageDisplayType_URI". If the image is displayed, the value will be thesauri/imageshowtype/displayimage. The other value is thesauri/imageshowtype/undisplayimage
* Should we only publish the image that the museum has the copyright?
* We ignore column "RenditiaonNumber".

___

### Model Screenshot
[Click here to view the model sreenshot](https://github.com/InformationIntegrationGroup/saam-lod/blob/master/crm-models/sreenshot/WebObjectImages.png)

### Semantic Types
#### Object_URI
*PyTransform* 
```
return "object/"+getValue("ObjectNumber")
```
*Mapping* `classLink` of `E22_Man-Made_Object1 `

#### ObjectImage_URI
*PyTransform* 
```
direct=getValue("ObjectNumber")[0:4]
if getValue("FileName"):
    return "http://americanart.si.edu/images/"+direct+"/"+getValue("FileName")
else:
    return ""
```
*Mapping* `classLink` of `E38_Image1`

Note: 
* The image directory is always the first 4 digits of the accession number. So the image for the accession number, 1981.76 would be 1981.76_1a.jpg and would found in the location: http://americanart.si.edu/images/1981/1981.76_1a.jpg. If a row has no value of FileName, the ObjectImage_URI will not be generated.
* It is the real url of the image. When you input it in the web browser, a image will display.
* According to the table, every object has no more than one image.

#### ObjRightType_URI
*PyTransform* 
```
if getValue("ObjectImage_URI"):
    right=getValue("ObjRightsType")
    if len(right)<=0:
        return ""
    if right.find("Unrestricted")>=0:
        return "thesauri/objrightstype/unrestricted"
    if right.find("Restricted")>=0:
        return "thesauri/objrightstype/restricted"
    if right.find("Undetermined")>=0:
       return "thesauri/objrightstype/undetermined"
    if right.find("Copyright Not Applicable")>=0:
       return ""
    if right.find("Not Assigned")>=0:
       return ""
else:
      return ""
```
*Mapping* `classLink` of `E30_Right1 `

Note: 
* Jane:"if !getValue("ObjectImage_URI"): " does not work. 
* There are many objects their objrightstype is null and filename is not null.How to deal with them? We searched them on the  museum web, and found that their images were displayed. 

#### ImageDisplay_URI
*PyTransform* 
```
if getValue("ObjectImage_URI") and getValue("ObjRightsType"):
    n1= getValue("Rank")
    n2= getValue("PrimaryDisplay")
    n3= getValue("ObjRightsType")
    if int(n1)==1 and int(n2)==1 and (n3.find("Unrestricted")>=0):
        return "thesauri/imagedisplaytype/displayimage"
    else:
        return "thesauri/imagedisplaytype/undisplayimage"
else:
    return ""
```
*Mapping* `classLink` of `E55_Type1`

#### MediaType_URI
*PyTransform* 
```
if getValue("ObjectImage_URI"):
    type=getValue("MediaType").replace(" - ","-")
    type=type.replace(" ","-")
    return "thesauri/mediatype/"+type
else:
    return ""
```
*Mapping* `classLink` of `E55_Type2 `

#### FileName_URI
*PyTransform* 
```
if getValue("ObjectImage_URI"):
    return "object/"+getValue("ObjectNumber")+"/images/filename"
else:
    return ""
```
*Mapping* `classLink` of `E75_Conceptual_Object_Appellation>`


### Thesauri
#### ObjRightsType_URI
*Definition Example*
```
<crm:E55_Type rdf:about="http://collection.americanart.si.edu/id/thesauri/objrightstype/unrestricted">
       <rdf:type rdf:resource="http://www.cidoc-crm.org/cidoc-crm/E30_Right"/>
       <rdf:type rdf:resource="http://www.w3.org/2004/02/skos/core#Concept"/>
       <skos:inScheme rdf:resource="http://collection.americanart.si.edu/id/thesauri/objrighsttype"/>
       <skos:prefLabel>unrestricted right </skos:prefLabel>
    </crm:E55_Type> 
```

*Distinct Values*
```
Restricted (Nonexclusive License Digital)
Restricted (Nonexclusive License)
Undetermined
Unrestricted (Confirmation of Gift)
Restricted (Nonexclusive License, Amended)
Copyright Not Applicable
Restricted (See File)
NULL
Unrestricted (Transfer of Copyright)
Unrestricted*
Unrestricted (Public Domain)
Undetermined (Use Disclaimer)
Unrestricted
Unrestricted (Deed of Gift)
Undetermined*
(not assigned)
```
Note: 
* We define three different right types that are "restricted","unrestricted",and "undetermined". 
* We should talk with the museum experts about the meanings of other values, which are  "copyright not applicable","NULL" or "(not assigned)".
* We consider using  "cdm:P105_right_held_by" rather than "cdm:P140_is_subject_to".
* We also can deal with it by the following :
```
<owl:DatatypeProperty rdf:about="***/PX_has_copyright">
	<rdfs:subPropertyOf rdf:resource="http://erlangen-crm.org/current/P3_has_note"/>
	<rdfs:label>has copyright</rdfs:label>
	<rdfs:comment>This is a sub-property of crm:P3_has_note, used to represent copyright information</rdfs:comment>
</owl:DatatypeProperty>
```


#### MediaType_URI
*Definition Example*
```
    <crm:E55_Type rdf:about="http://collection.americanart.si.edu/id/thesauri/mediatype/Black-and-White-Print">
         <rdf:type rdf:resource="http://www.w3.org/2004/02/skos/core#Concept"/>
         <skos:inScheme rdf:resource="http://collection.americanart.si.edu/id/thesauri/mediatype"/>
         <skos:prefLabel>Black-and-White-Print</skos:prefLabel>
    </crm:E55_Type> 
```
*Distinct Values*
```
Negative
Slide
Black and White Print
Color Transparency
Digital Image - from CT
Digital Image - Direct Capture
Digital Image - from Slide
```
#### ImageDisplayType_URI
*Definition Example*
```
   <crm:E55_Type rdf:about="http://collection.americanart.si.edu/id/thesauri/imagedisplaytype/undisplayimage">
        <rdf:type rdf:resource="http://www.w3.org/2004/02/skos/core#Concept"/>
        <skos:inScheme rdf:resource="http://collection.americanart.si.edu/id/thesauri/imagedisplaytype"/>
        <skos:prefLabel>undisplay image</skos:prefLabel>
    </crm:E55_Type> 
```
*Distinct Values*
```
undisplayimage
displayimage
```

### Object Properties

Source `E22_Man-Made_Object1` property `P138i_has_representation `  target `E38_Image1`

Source `E38_Image1` property `P104_is_subject_to`  target ` E30_Right1`

Source `E38_Image1` property `P1_is_identified_by`  target ` E75_Conceptual_Object_Appellation1`

Source `E38_Image1` property  `crm:P2_has_type`  target `E55_Type1`

Source `E38_Image1` property  `crm:P2_has_type`  target `E55_Type2`

Source `E75_Conceptual_Object_Appellation1` property `rdfs:label`  target `column “FileName”`

### RDF Example
```
<object/1879.1/images/filename> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E75_Conceptual_Object_Appellation> .
<object/1879.1/images/filename> <http://www.w3.org/2000/01/rdf-schema#label> "1879.1_1a.jpg" .
<http://americanart.si.edu/images/1879/1879.1_1a.jpg> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E38_Image> .
<thesauri/objrightstype/unrestricted> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E30_Right> .
<http://americanart.si.edu/images/1879/1879.1_1a.jpg> <http://www.cidoc-crm.org/cidoc-crm/P104_is_subject_to> <thesauri/objrightstype/unrestricted> .
<http://americanart.si.edu/images/1879/1879.1_1a.jpg> <http://www.cidoc-crm.org/cidoc-crm/P1_is_identified_by> <object/1879.1/images/filename> .
<thesauri/imagedisplaytype/undisplayimage> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E55_Type> .
<http://americanart.si.edu/images/1879/1879.1_1a.jpg> <http://www.cidoc-crm.org/cidoc-crm/P2_has_type> <thesauri/imagedisplaytype/undisplayimage> .
<thesauri/mediatype/Digital-Image-from-CT> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E55_Type> .
<http://americanart.si.edu/images/1879/1879.1_1a.jpg> <http://www.cidoc-crm.org/cidoc-crm/P2_has_type> <thesauri/mediatype/Digital-Image-from-CT> .
<object/1879.1> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E22_Man-Made_Object> .
<object/1879.1> <http://www.cidoc-crm.org/cidoc-crm/P138i_has_representation> <http://americanart.si.edu/images/1879/1879.1_1a.jpg> .
```

### Question
* We ignore column "RenditiaonNumber".
* The column `objrightstype` has following values:
```
Restricted (Nonexclusive License Digital)
Restricted (Nonexclusive License)
Undetermined
Unrestricted (Confirmation of Gift)
Restricted (Nonexclusive License, Amended)
Copyright Not Applicable
Restricted (See File)
NULL
Unrestricted (Transfer of Copyright)
Unrestricted*
Unrestricted (Public Domain)
Undetermined (Use Disclaimer)
Unrestricted
Unrestricted (Deed of Gift)
Undetermined*
(not assigned)
```
* We defined three different right types that are "restricted","unrestricted",and "undetermined" by this time. We want to know the meanings of  "copyright not applicable","NULL" or "(not assigned)".
* Should we only publish the image that the museum has the copyright?
