### Sample Data

```

```

___

### Semantic Types
#### 
*PyTransform* 
```
```
*Mapping* `classLink` of ` `


### Thesauri
#### 
*Definition Example*
```
```

*Distinct Values*
```
```

### Object Properties

Source `E21_Person1` property  ` PE_has_main_representation`  target `E38_Image2`

Source `E21_Person1` property  `P138i_has_representation`  target ` E38_Image1`

Source `E38_Image1` property  `P2_has_type`  target `E55_Type1`

Source `E38_Image1` property  `P3_has_note`  target `column "PublicCaption"`

Source `E38_Image1` property  `P1_is_identified_by`  target `  E75_Conceptual_Object_Appellation1`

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