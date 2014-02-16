### Sample Data

```

```

Note: 
* We don't know the meaning of the column ObjectStatus. We ignored it by this time.
* We don't know the meaning of the column Dated. We ignored it by this time. Is it about the production or aquisition？
* The Column DateBegin and DateEnd are used only for searching. We ignored them.
* The Column Dimensions is ignored because we use the table WebObjCaption-dimensions instead.

___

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
return "thesauri/classification/"+getValue("Classification")
```
*Mapping* `classLink` of `E55_Type3`

#### SubClassification_URI
*PyTransform* 
```
return "thesauri/classification/"+getValue("SubClassification")
```
*Mapping* `classLink` of `E55_Type4`


#### Title_URI
*PyTransform* 
```
return "object/"+getValue("ojbectnumber")+"/title"
```
*Mapping* `classLink` of `E35_Title1 `

#### CopyRight_URI
*PyTransform* 
```
return "object/"+getValue("ojbectnumber")+"/copyright"
```
*Mapping* `classLink` of `E30_Right1`

Note: 
* Another choice is to define PE_copyright_description. Which is better? 
* if the value of the field CreditLineRepro is null, does it mean that the art museum has the right? If it is true, we will add "P105_right_held_by the museum".

#### Acquisition_URI
*PyTransform* 
```
return "object/"+getValue("ojbectnumber")+"/acquisition"
```
*Mapping* `classLink` of `E8_Acquisition1`


### Thesauri
#### 
*Definition Example*
```
```

*Distinct Values*
```
```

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

Source `E42_Identifier1` property  `rdfs:Label`  target `column "id"`
Source `E42_Identifier2` property  `rdfs:Label`  target `column "objectnumber"   `
Source `E42_Identifier1` property  `P2_has_type`  target `E55_Type1`
Source `E42_Identifier2` property  `P2_has_type`  target `E55_Type2`
Source `E35_Title1` property  `rdfs:label`  target `column "Title"`
Source `E30_Right1` property  `p3_has_note`  target `column "CreditLineRepro"`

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
