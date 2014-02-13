### Sample Data

```
ObjectID,ObjectNumber,ObjRightsType,RenditionNumber,Rank,PrimaryDisplay,MediaType,FileName
11083,"1879.1","Unrestricted (Public Domain)","1879.1_1",1,1,"Digital Image - from CT","1879.1_1a.jpg"
21145,"1882.1.7","Unrestricted (Public Domain)","1882.1.7_1",1,1,"Digital Image - from CT","1882.1.7_1a.jpg"
```
ObjectID | ObjectNumber | ObjRightsType | RenditionNumber | Rank | PrimaryDisplay | MediaType | FileName
--- | --- | --- | --- |--- | --- | --- | --- |
11083 | 1879.1 | Unrestricted (Public Domain) | 1879.1_1 | 1 | 1 | Digital Image - from CT | 1879.1_1a.jpg
21145 | 1882.1.7 | Unrestricted (Public Domain) | 1882.1.7_1 | 1 | 1 | Digital Image - from CT | 1882.1.7_1a.jpg
```
```
Note: 
*Display images if (Rank=1 and PrimaryDisplay=1 and (ObjrightsType is not Restricted(see File)). Now we insert a column "ImageDisplayType_URI". If the image is displayed, the value will be thesauri/imageshowtype/displayimage. The other value is thesauri/imageshowtype/undisplayimage
*Should we only publish the image that the museum has the copyright?
*We ignore column "RenditiaonNumber".
___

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
if len(getValue("FileName"))>1:
    return "http://americanart.si.edu/images/"+direct+"/"+getValue("FileName")
```
*Mapping* `classLink` of `E38_Image1`

Note: 
* The image directory is always the first 4 digits of the accession number. So the image for the accession number, 1981.76 would be 1981.76_1a.jpg and would found in the location: http://americanart.si.edu/images/1981/1981.76_1a.jpg. If a row has no value of FileName, the ObjectImage_URI will not be generated.
* According to the table, every object has no more than one image.

#### ObjRightType_URI
*PyTransform* 
```
right=getValue("ObjRightsType")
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
if len(right)<=0:
    return ""
```
*Mapping* `classLink` of `E30_Right1 `

#### 
*PyTransform* 
```

```
*Mapping* `classLink` of ` `

#### 
*PyTransform* 
```

```
*Mapping* `classLink` of ` `

#### 
*PyTransform* 
```

```
*Mapping* `classLink` of ` `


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

#### MediaType_URI
*Definition Example*
```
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


### Object Properties

Source `  ` property  `   `  target `   `



### SAAM Ontology

#### 
```
```