### Sample Data

```
ObjectStatus,ObjectID,objectnumber,Classification,SubClassification,Title,Medium,dated,datebegin,dateend,Creditline,Dimensions,CreditLineRepro																																																																																																																																																																																																																																																			
"Accessioned Object",65,"1988.16","Graphic Arts","Print","Untitled--Lovers/Night Sky","etching and monotype on paper",1987,1987,1987,"Gift of the artist","sheet and image: 44 x 30 in. (111.7 x 76.2 cm)","? 1988, K. Achepol"																																																																																																																																																																																																																																																		
"Accessioned Object",352,"1983.63.52","Photography","Photoprint","Mars Hill College, N.C.","gelatin silver print","ca. 1978",1978,1978,"Transfer from the National Endowment for the Arts","? Rob Amberg"																																																																																																																																																																																																																																																			
```
ObjectStatus | ObjectID | objectnumber | Classification | SubClassification | Title | Medium | dated | datebegin | dateend | Creditline | Dimensions | CreditLineRepro |
--- | ---| --- | ---|--- | ---| --- | ---|--- | ---| --- | ---| ---|
Accessioned Object | 65 | 1988.16 | Graphic Arts | Print | Untitled--Lovers/Night Sky | etching and monotype on paper | 1987 | 1987 | 1987 | Gift of the artist | sheet and image: 44 x 30 in. (111.7 x 76.2 cm) | ? 1988 |  K. Achepol																																																																																																																																																																																																																																																		
Accessioned Object | 352 | 1983.63.52 | Photography | Photoprint | Mars Hill College |  N.C. | gelatin silver print | ca. 1978 | 1978 | 1978 | Transfer from the National Endowment for the Arts | ? Rob Amberg |	

Note: 
* We don't know the meaning of the column ObjectStatus. We ignored it by this time.
* We don't know the meaning of the column Dated. We ignored it by this time. Is it about the production or aquisition？
* The Column DateBegin and DateEnd are used only for searching. We ignored them.
* The Column Dimensions is ignored because we use the table WebObjCaption-dimensions instead.
* We need to talk with the museum experts about the copyright. We built the model that regarded the museum as the keeper and the owner of all objects at this time.  

___

### Model Screenshot
[Screenshot part1](https://github.com/InformationIntegrationGroup/saam-lod/blob/master/crm-models/sreenshot/WebObjCaption-1.PNG)

[Screenshot part2](https://github.com/InformationIntegrationGroup/saam-lod/blob/master/crm-models/sreenshot/WebObjCaption-2.PNG)

[Screenshot part3](https://github.com/InformationIntegrationGroup/saam-lod/blob/master/crm-models/sreenshot/WebObjCaption-3.PNG)

[Screenshot part4](https://github.com/InformationIntegrationGroup/saam-lod/blob/master/crm-models/sreenshot/WebObjCaption-4.PNG)

### Semantic Types
#### Object_URI
*PyTransform* 
```
return "object/"+getValue("objectnumber")
```
*Mapping* `classLink` of `E22_Man-Made_Object1 `

#### ObjectNumberIdentifier_URI
*PyTransform* 
```
return "object/"+getValue("objectnumber")+"/objnum"
```
*Mapping* `classLink` of `E42_Identifier1 `

#### ObjectIDIdentifier_URI
*PyTransform* 
```
return "object/"+getValue("objectnumber")+"/id"
```
*Mapping* `classLink` of `E42_Identifier2 `

#### ObjnumType_URI
*value* 
```
"thesauri/identifier/objnum"
```
*Mapping* `classLink` of `E55_Type1 `

#### IDType_URI
*value* 
```
"thesauri/identifier/id"
```
*Mapping* `classLink` of `E55_Type2 `

#### Classification_URI
*PyTransform* 
```
if getValue("Classification"):
    return "thesauri/classification/"+getValue("Classification").replace(" ","-")
else:
    return ""
```
*Mapping* `classLink` of `E55_Type3`

#### SubClassification_URI
*PyTransform* 
```
if getValue("SubClassification"):
    return "thesauri/classification/"+getValue("SubClassification").replace(" ","-")
else:
    return ""
```
*Mapping* `classLink` of `E55_Type4`


#### Title_URI
*PyTransform* 
```
return "object/"+getValue("objectnumber")+"/title"
```
*Mapping* `classLink` of `E35_Title1 `

#### CopyRight_URI
*PyTransform* 
```
if getValue("CreditLineRepro"):
    return "object/"+getValue("objectnumber")+"/copyright"
else:
    return ""
```
*Mapping* `classLink` of `E30_Right1`

Note: 
* Another choice is to define PE_copyright_description. Which is better? 
* if the value of the field CreditLineRepro is null, does it mean that the art museum has the right? If it is true, we will add "P105_right_held_by the museum".

#### Acquisition_URI
*PyTransform* 
```
if getValue("Creditline"):
    return "object/"+getValue("objectnumber")+"/acquisition"
else:
    return ""
```
*Mapping* `classLink` of `E8_Acquisition1`

#### Acquisition_Same_URI
*PyTransform* 
```
return getValue("Acquisition_URI")
```
*Mapping* `classLink` of `E10_Transfer_of_Custody1`

Note: 
* We checked the table and found that every object has no more than one record about its acquisition. So we don't need to consider P9_consist_of.
* Do we need to define acquisition types?  They are not normalized. We used has_note to record them by this time.

#### Museum_URI
*value* 
```
"http://collection.americanart.si.edu/id/the-american-art-museum"
```
*Mapping* `classLink` of `E40_Legal_Body1`

### Thesauri
#### Classificiation
*Definition Example*
```
<crm:E55_Type rdf:about="http://collection.americanart.si.edu/id/thesauri/classification/Sculpture">
	<rdf:type rdf:resource="http://www.w3.org/2004/02/skos/core#Concept"/>
	<skos:scopeNote>note about the term.</skos:scopeNote>
	<skos:inScheme rdf:resource="http://collection.americanart.si.edu/id/thesauri/classcification"/>
	<skos:prefLabel>Sculpture</skos:prefLabel>
        <topConceptOf xmlns="http://www.w3.org/2008/05/skos#" rdf:resource="http://collection.americanart.si.edu/id/thesauri/classification"/>

</crm:E55_Type>
```

*Distinct Values*
```
Media Arts
Sculpture
Collage
Photography
Decorative Arts
Silhouette
Painting
Drawing
Graphic Arts
Other
Installation Art
Not Assigned
```


#### SubClassification
*Definition Example*
```
<crm:E55_Type rdf:about="http://collection.americanart.si.edu/id/thesauri/classification/Furniture">
	<rdf:type rdf:resource="http://www.w3.org/2004/02/skos/core#Concept"/>
	<skos:scopeNote>note about the term.</skos:scopeNote>
	<skos:inScheme rdf:resource="http://collection.americanart.si.edu/id/thesauri/classcification"/>
	<skos:prefLabel>Furniture</skos:prefLabel>
	<skos:broader rdf:resource="http://collection.americanart.si.edu/id/thesauri/classcification/ Decorative-Arts"/>
</crm:E55_Type>

<skos:ConceptScheme rdf:about="http://collection.americanart.si.edu/id/thesauri/classcification">
	<rdfs:label>object classcification</rdfs:label>
	<rdfs:comment>Type of object</rdfs:comment>
	<dc:contributor>The American Art  Museum</dc:contributor>
</skos:ConceptScheme>
```

*Distinct Values*

SubClassification | Classification |
--- |  --- |
Furniture | Decorative Arts
Glass     | Decorative Arts
Jewelry	  | Decorative Arts
Ceramic	  | Decorative Arts
Fiber	  | Decorative Arts
Miniature | Drawing
Block/plate/stencil	 | Graphic Arts
Print	                 | Graphic Arts
Mechanical Reproduction	 | Graphic Arts
Book	                 | Graphic Arts
Archival Material | Other
Miniature   | Painting
Mural	    | Painting
Mixed Media | Painting
Phototransparency	     | Photography
Photoprint	             | Photography
Photomechanical Reproduction | Photography
Maquette     | Sculpture
Relief	     | Sculpture
Assemblage   | Sculpture
Kinetic	     | Sculpture
Medal	     | Sculpture
Miniature    | Sculpture
Medal-Sample | Sculpture | 

Note：These values are extracted directly from the database. That means they only include the classifications used in the Web.Should we include all classifications that this museum used?

#### identifier
*Definition Example*
```
<crm:E55_Type rdf:about="http://collection.americanart.si.edu/id/thesauri/identifier/objnum>
       <rdf:type rdf:resource="http://www.w3.org/2004/02/skos/core#Concept"/>
       <skos:scopeNote>register number used in the management</skos:scopeNote>
       <skos:inScheme rdf:resource="http://collection.americanart.si.edu/id/thesauri/identifier"/>
       <skos:prefLabel>objnum</skos:prefLabel>
 </crm:E55_Type>
 
 <rdf:Description rdf:about="http://collection.americanart.si.edu/id/thesauri/identifier">
     <rdf:type rdf:resource="http://www.w3.org/2008/05/skos#ConceptScheme"/>
</rdf:Description>
```
*Distinct Value*
```
objnum
id
```
### Object Properties

Source `E22_Man-made_Object1` property  `P48_has_preferred_identifier   `  target `E42_Identifier1`

Source `E22_Man-made_Object1` property  `P1_is_identified_by`  target `E42_Identifier1`

Source `E22_Man-made_Object1` property  `PE_object_mainclass`  target `E55_Type3`

Source `E22_Man-made_Object1` property  `PE_object_subclass`  target  `E55_Type4`

Source `E22_Man-made_Object1` property  `P102_has_title`  target  `E35_Title1`

Source `E22_Man-made_Object1` property  `PE_medium_description`  target  `column "Medium"`

Source `E22_Man-made_Object1` property  `P104_is_subject_to`  target  `E30_Right1`

Source `E22_Man-made_Object1` property  `P52_has_current_owner`  target  `E40_Legal_Body1`

Source `E22_Man-made_Object1` property  `P50_has_current_keeper`  target  `E40_Legal_Body1`

Source `E22_Man-made_Object1` property  `P30i_custody_transferred_through`  target `E10_Transfer_of_Custody1`

Source `E22_Man-made_Object1` property  `P24i_changed_ownership_through `  target  `E8_Acquisition1`

Source `E42_Identifier1` property  `rdfs:Label`  target `column "id"`

Source `E42_Identifier2` property  `rdfs:Label`  target `column "objectnumber"   `

Source `E42_Identifier1` property  `P2_has_type`  target `E55_Type1`

Source `E42_Identifier2` property  `P2_has_type`  target `E55_Type2`

Source `E35_Title1` property  `rdfs:label`  target `column "Title"`

Source `E30_Right1` property  `p3_has_note`  target `column "CreditLineRepro"`

Source `E8_Acquisition1` property  `P3_has_note`  target `column "CreditLine"`

Source `E8_Acquisition1` property  `P22_transferred_title_to`  target `E40_Legal_Body1`

Source `E8_Acquisition1` property  `P24_transferred_title_of`  target `E22_Man-made_Object1`

Source `E8_Acquisition1` property  `P29_custody_received_by`  target ` E40_Legal_Body1`

Source `E8_Acquisition1` property  `P30_transferred_custody_of `  target `E22_Man-made_Object1`


### SAAM Ontology

#### PE_object_mainclass
```
    <owl:ObjectProperty rdf:about="http://collection.americanart.si.edu/id/ontologies#PE_object_mainclass">
         <rdfs:domain rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E22_Man-Made_Object"/>
         <rdfs:subPropertyOf rdf:resource="http://www.cidoc-crm.org/cidoc-crm#P2_has_Type"/>
         <rdfs:label>object classification</rdfs:label>
    </owl:ObjectProperty>
```

#### PE_object_subclass
```
    <owl:ObjectProperty rdf:about="http://collection.americanart.si.edu/id/ontologies#PE_object_subsclass">
             <rdfs:domain rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E22_Man-Made_Object"/>
             <rdfs:subPropertyOf rdf:resource="http://www.cidoc-crm.org/cidoc-crm#P2_has_Type"/>
             <rdfs:label>object subclassification</rdfs:label>
    </owl:ObjectProperty>
```
Note：
The mainclass is broder than subclass.  In general, we only need to record the subclass. But some objects have not subclass,so we record mainclass too.

#### PE_medium_description
```
   <owl:DatatypeProperty rdf:about="http://collection.americanart.si.edu/id/ontologies/PE_medium_description">
	<rdfs:subPropertyOf rdf:resource="http://erlangen-crm.org/current/P3_has_note"/>
	<rdfs:label>medium</rdfs:label>
	<rdfs:comment>This is a sub-property of crm:P3_has_note, used to represent a medium description of an object</rdfs:comment>
   </owl:DatatypeProperty>
```
Note: The medium column in the table has 5821 different values. I think it is not normalized.So we did not define thesauri for it. If it is normalized, we may consider use P16_used_specific_object.

### RDF Example
```
<crm:E22_Man-Made_Object rdf:about="object/1983.16.3">
    <crm:P48_has_preferred_identifier rdf:resource="object/1983.16.3/objnum"/> 
    <ontologies#PE_object_mainclass rdf:resource="<thesauri/classification/Photography"/>
    <ontologies#PE_object_subsclass rdf:resource="thesauri/classification/Photoprint"/>
    <ontologies/PE_medium_description> "gelatin silver print" </ontologies/PE_medium_description>
    <crm:P102_has_title rdf:resource="object/1983.16.3/title"/>
    <crm:P104_is_subject_to  rdf:resource="object/1983.16.3/copyright"/> 
    <crm:P1_is_identified_by   rdf:resource="object/1983.16.3/id"/>
    <crm:P52_has_current_owner rdf:resource="the-british-museum"/>
    <crm:P50_has_current_keeper rdf:resource="the-british-museum"/>
    <crm:P30i_custody_transferred_through rdf:resource="object/1983.16.3/acquisition"/>
    <crm:P24i_changed_ownership_through rdf:resource="object/1983.16.3/acquisition"/>
    <crm:P49_has_former_or_current_keeper rdf:resource="person-institution/3243"/>(we don't include it now)
    <crm:P51_has_former_or_current_owner rdf:resource="person-institution/3243"/>(we don't include it now)
</crm:E22_Man-Made_Object>

<crm:E8_Acquisition rdf:about="object/1983.16.3/acquisition">
        <crm:P3_has_note>Gift of George McNeil</crm:P3_has_note>
    <rdf:type rdf:resource="http://www.cidoc-crm.org/cidoc-crm#/E10_Transfer_of_Custody"/>
    <crm:P22_transferred_title_to rdf:resource="the-american-art-museum"/>
    <crm:P24_transferred_title_of rdf:resource="object/1983.16.3"/>
    <crm:P29_custody_received_by rdf:resource="the-american-art-museum"/>
    <crm:P30_transferred_custody_of rdf:resource="object/1983.16.3"/>
    <crm:P23_transferred_title_from rdf:resource="person-institution/3243"/>(we don't include it now)
    <crm:P28_custody_surrendered_by rdf:resource="person-institution/3243"/>(we don't include it now)
    <crm:P4_has_time-span rdf:resource="object/1983.16.3/acquisition/date"/>(we don't include it now)
    <crm:P2_has_type rdf:resource="thesauri/acquisition/gift"/>(we don't include it now.)
</crm:E8_Acquisition>

<crm:E40_Legal_Body rdf:about="the-american-art-museum"/>
<crm:E30_Right rdf:about="object/1983.16.3/copyright" />
<crm:E55_Type  rdf:about="thesauri/classification/Photography"/>  
<crm:E55_Type  rdf:about="thesauri/classification/Photoprint"/>  

<crm:E35_Title rdf:about="object/1983.16.3/title">
   <rdf:label> "Sutton Place, Anne Morgan's Townhouse on Corner, Northeast Corner of East 57th Street, Manhattan" .</rdf:label>
</crm:E35_Title>

<crm:E42_Identifier rdf:about="object/1983.16.3/id">
   <crm:P2_has_type rdf:resource="thesauri/identifier/id"/>
   <rdfs:label>"25"</rdfs:label>
</crm:E42_Identifier>

<crm:E55_Type rdf:about="thesauri/identifier/id"/>

<crm:E42_Identifier rdf:about="object/1983.16.3/objnum">
   <crm:P2_has_type rdf:resource="thesauri/identifier/id"/>
   <rdfs:label>"1983.16.3"</rdfs:label>
</crm:E42_Identifier>

<crm:E55_Type rdf:about="thesauri/identifier/objnum"/>
```

### Question
* We don't know the meaning of the column ObjectStatus. We ignored it by this time.
* We don't know the meaning of the column Dated. We ignored it by this time. Is it about the production or aquisition？
* The Column DateBegin and DateEnd are used only for searching. We ignored them.
* We want to know copyright types. We built the model that regarded the museum as the keeper and the owner of all objects by this time.