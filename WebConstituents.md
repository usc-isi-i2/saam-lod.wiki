### Sample Data

```
ConstituentID,AlphaSort,LastName,FirstName,DisplayName,BeginDate,EndDate,DisplayDate,Code,Nationality,Suffix,NameTitle,ConstituentType
2985,"Long, McKendree Robbins","Long", "McKendree Robbins","Rev. McKendree Robbins Long, Sr.",1888,1976,"born Statesville, NC 1888-died Statesville, NC 1976","Verified","American","Sr.","Rev.","Individual"
```

ConstituentID | AlphaSort | LastName | FirstName | DisplayName | BeginDate | EndDate | DisplayDate | Code | Nationality | Suffix | NameTitle | ConstituentType
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | 
2985|Long, McKendree Robbins | Long|McKendree Robbins | Rev. McKendree Robbins Long, Sr. | 1888 | 1976 |	born Statesville, NC 1888-died Statesville, NC 1976 | Verified | American | Sr. | Rev. | Individual
5640 | Brown, Evan Javan | Brown | Evan Javan | Evan Javan Brown, Sr. | 1897 | 1980 | born Buckhead, GA 1897-died NC 1980 | Verified | American | Sr. |  | Individual

Note: the initial table includes individuals and institutions. The column "ConstituentType" is used to distinguish a person from an institute. Because there are differences between them, so we create views to split the initial table into two. The column "ConstituentID" is used to identify a person or an institute, which is used in other tables. So we use PersonInstitution_URI as the class name in the new tables .

The columns "displaydate" and "AlphaSort"  will be ignored.
---
### Semantic Types
#### PersonInstitution_URI
*PyTransform* 
```
return "person-institution/"+getValue("ConstituentID")
```
*Mapping* `classLink` of `E21_Person1`


#### PersonInstitutionIdentifier_URI
*PyTransform* 
```
return "person-institution/"+getValue("ConstituentID")+"/id"
```
*Mapping* `classLink` of `E42_Identifier1`


#### Code_URI
*PyTransform* 
```
return "thesauri/code/"+getValue("Code")
```
*Mapping* `classLink` of `E55_Type1`

Note:We need to define thesauri for these different types.
We need to talk with the museum experts.

#### NationalityThesauri_URI
*PyTransform* 
```
return "thesauri/nationality/"+getValue("Nationality")
```
*Mapping* `classLink` of `E74_Group1`

Note:We need to define thesauri for these different nationalities.

#### Appellation_URI
*PyTransform* 
```
return "person-institution/"+getValue("ConstituentID")+"/appellation/1"
```
*Mapping* `classLink` of `E82_Actor_Appellation1`

Note: Some people have many appellations, which are recorded in the table "WebConAltNames".The number after the appellation needs to be increased. How to realize it in Karma?
We use appellation/prefername/ , appellation/VariantName ,and so on.

#### Birth_URI
*PyTransform* 
```
return "person-institution/"+getValue("ConstituentID")+"/birth"
```
*Mapping* `classLink` of `E67_Birth1`

#### Death_URI
*PyTransform* 
```
return "person-institution/"+getValue("ConstituentID")+"/death" 
```
*Mapping* `classLink` of `E69_Death1`

#### BeginDate_URI
*PyTransform* 
```
return "person-institution/"+getValue("ConstituentID")+"/birth/date"
```
*Mapping* `classLink` of `E52_Time-Span1`

#### EndDate_URI
*PyTransform* 
```
return "person-institution/"+getValue("ConstituentID")+"/death/date"
```
*Mapping* `classLink` of `E52_Time-Span2`

### thesauri
#### Code_URI
*Definition example*
```
   <crm:E55_Type rdf:about="http://collecion.americanart.si.edu/id/thesauri/code/Verified">
       <rdf:type rdf:resource="http://www.w3.org/2004/02/skos/core#Concept"/>
       <skos:inScheme rdf:resource="http://collecion.americanart.si.edu/id/thesauri/code"/>
       <skos:prefLabel>Verified</skos:prefLabel>
    </crm:E55_Type>
```
Note: We can define ontology to realize it. Which one is better?
```
     <owl:ObjectProperty rdf:about="http://collecion.americanart.si.edu/id/ontologies#PE_code">
         <rdfs:domain rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E39_Actor"/>
        <rdfs:subPropertyOf rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E55_Type"/>
        <rdfs:label>person/institution code</rdfs:label>
    </owl:ObjectProperty>
```

#### NationalityThesauri_URI
*Definition example*
```
   <crm:E55_Type rdf:about="http://collecion.americanart.si.edu/id/thesauri/nationality/American">
       <rdf:type rdf:resource="http://erlangen-crm.org/current#E74_Group"/>
       <rdf:type rdf:resource="http://www.w3.org/2004/02/skos/core#Concept"/>
       <skos:inScheme rdf:resource="http://collecion.americanart.si.edu/id/thesauri/nationality"/>
       <skos:prefLabel>American</skos:prefLabel>
    </crm:E55_Type> 
```

### Object Properties

source `E21_Person1` property `P100i_died_in` target `E69_Death1`

source `E21_Person1` property `P1_is_identified_by` target `E82_Actor_Appellation1`

source `E21_Person1` property `P48_has_preferred_identifier` target `E42_Identifier1`

source `E21_Person1` property `P98i_was_born` target `E67_Birth1`

source `E21_Person1` property `http://www.cidoc-crm.org/cidoc-crm/P100i_died_in` target `E69_Death1`

E21_Person1  P107i_is_current_or_former_member_of   E74_Group1

E21_Person1  E55_Type1  PE_code

E21_Person1  PE_has_note_displaydate  column "DisplayDate"

E82_Actor_Appellation1  rdf-schema#label column "DisplayName"

E82_Actor_Appellation1 PE_suffix column "Suffix" 

E82_Actor_Appellation1 PE_nametitle column "NameTitle" 

E82_Actor_Appellation1 PE_lastname column "LastName"

E82_Actor_Appellation1 PE_firstname column "FirstName"

E82_Actor_Appellation1 PE_alphasortname column "AlphaSort"

E42_Identifier1 rdf-schema#label  column "ConstituentID"

E52_Time-Span2  P82_at_some_time_within  column "EndDate" 

E52_Time-Span1  P82_at_some_time_within  column "BeginDate"

E67_Birth1 P4_has_time-span  Birth_URI

E69_Death1  P4_has_time-span  Death_URI



###SAAM Ontology
Note: The nationality of some person is not sure. So we define PE_probably_is_current_or_former_member_of (or PE_probably_has_nationality). Which one is better?
We will change it. PE_claimed_current_or_former_member of. or probably.

#### PE_probably_is_current_or_former_member_of
```
   <!-- http://collecion.americanart.si.edu/id/ontologies#PE_probably_is_current_or_former_member_of-->
    <owl:ObjectProperty rdf:about="http://collecion.americanart.si.edu/id/ontologies#PE_probably_is_current_or_former_member_of">
        <rdfs:domain rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E39_Actor"/>
        <rdfs:range rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E74_Group"/>
        <rdfs:subPropertyOf rdf:resource="http://www.cidoc-crm.org/cidoc-crm#P107i_is_current_or_former_member_of"/>
    </owl:ObjectProperty>

    <owl:ObjectProperty rdf:about="rdf:resource="http://www.cidoc-crm.org/cidoc-crm#P107i_is_current_or_former_member_of">
        <rdfs:subPropertyOf http://collecion.americanart.si.edu/id/ontologies#PE_probably_is_current_or_former_member_of"/>
    </owl:ObjectProperty>
```

#### PE_probably_has_nationality
```
    <owl:ObjectProperty rdf:about="http://collecion.americanart.si.edu/id/ontology/PE_probably_has_nationality">
        <rdfs:subPropertyOf rdf:resource="http://erlangen-crm.org/current/P107i_is_current_or_former_member_of"/>
        <rdfs:domain rdf:resource="http://erlangen-crm.org/current/E39_Actor"/>
        <rdfs:range rdf:resource="http://erlangen-crm.org/current/E74_Group"/>
        <rdfs:label>probably nationality</rdfs:label>
        <rdfs:comment>This is the probably nationality of an E39 Actor.  It is a sub-property of P107i (is current or former member of) - thus the Nation is modelled as a group (E74)</rdfs:comment>
    </owl:ObjectProperty>
```

#### PE_has_note_displaydate"
```
   <owl:DatatypeProperty rdf:about="http://collecion.americanart.si.edu/id/ontologies#PE_has_note_displaydate">
        <rdfs:domain rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E39_Actor"/>
        <rdfs:subPropertyOf rdf:resource="http://www.cidoc-crm.org/cidoc-crm#P3_has_note"/>
    </owl:DatatypeProperty>
```


#### PE_firstname
```
     <owl:DatatypeProperty rdf:about="http://collecion.americanart.si.edu/id/ontologies#PE_firstname">
        <rdfs:domain rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E82_Actor_Appellation"/>
        <rdfs:subPropertyOf rdf:resource="http://www.w3.org/2000/01/rdf-schema#label"/>
    </owl:DatatypeProperty>
```

#### PE_lastname
```
    <owl:DatatypeProperty rdf:about="http://collecion.americanart.si.edu/id/ontologies#PE_lastname">
        <rdfs:domain rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E82_Actor_Appellation"/>
        <rdfs:subPropertyOf rdf:resource="http://www.w3.org/2000/01/rdf-schema#label"/>
    </owl:DatatypeProperty>
```

#### PE_suffix
```
    <owl:DatatypeProperty rdf:about="http://collecion.americanart.si.edu/id/ontologies#PE_suffix">
        <rdfs:domain rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E82_Actor_Appellation"/>
        <rdfs:subPropertyOf rdf:resource="http://www.w3.org/2000/01/rdf-schema#label"/>
    </owl:DatatypeProperty>
```


#### PE_nametitle
```
    <owl:DatatypeProperty rdf:about="http://collecion.americanart.si.edu/id/ontologies#PE_nametitle">
        <rdfs:domain rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E82_Actor_Appellation"/>
        <rdfs:subPropertyOf rdf:resource="http://www.w3.org/2000/01/rdf-schema#label"/>
    </owl:DatatypeProperty>
``` 

#### PE_alphasortname
```
    <owl:DatatypeProperty rdf:about="http://collecion.americanart.si.edu/id/ontologies#PE_alphasortname">
        <rdfs:domain rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E82_Actor_Appellation"/>
        <rdfs:subPropertyOf rdf:resource="http://www.w3.org/2000/01/rdf-schema#label"/>
    </owl:DatatypeProperty>
```