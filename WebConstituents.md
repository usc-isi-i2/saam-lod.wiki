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
