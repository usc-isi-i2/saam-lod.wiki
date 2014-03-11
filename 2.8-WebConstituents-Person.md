### Sample Data

```
ConstituentID,AlphaSort,LastName,FirstName,DisplayName,BeginDate,EndDate,DisplayDate,Code,Nationality,Suffix,NameTitle,ConstituentType
2985,"Long, McKendree Robbins","Long", "McKendree Robbins","Rev. McKendree Robbins Long, Sr.",1888,1976,"born Statesville, NC 1888-died Statesville, NC 1976","Verified","American","Sr.","Rev.","Individual"
```

ConstituentID | AlphaSort | LastName | FirstName | DisplayName | BeginDate | EndDate | DisplayDate | Code | Nationality | Suffix | NameTitle | ConstituentType
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | 
2985|Long, McKendree Robbins | Long|McKendree Robbins | Rev. McKendree Robbins Long, Sr. | 1888 | 1976 |	born Statesville, NC 1888-died Statesville, NC 1976 | Verified | American | Sr. | Rev. | Individual
5640 | Brown, Evan Javan | Brown | Evan Javan | Evan Javan Brown, Sr. | 1897 | 1980 | born Buckhead, GA 1897-died NC 1980 | Verified | American | Sr. |  | Individual|


Note: 
* The initial table includes individuals and institutions. The column "ConstituentType" is used to distinguish a person from an institute. Because there are differences between them, so we create views to split the initial table into two. The column "ConstituentID" is used to identify a person or an institute, which is used in other tables. So we use PersonInstitution_URI as the class name in the new tables. We think that the columns "displaydate" and "AlphaSort"  will be ignored.
* At first, we built a model includes BeginDate and EndDate. But we found the values are also included in the table WebCondates. And we build a view to compare these date. We found that values about some people in the two tables( WebConstituents.BeginDate WebCondates.DateBegSearch) are different. We think the displaydate and DateBegSearch are correct data. So we decided to delete birth and death date from the model of this table. 

---

### Model Screenshot
[model  screenshot part 1](https://github.com/InformationIntegrationGroup/saam-lod/blob/master/crm-models/sreenshot/WebConstituents-person-view1.png)


[model screenshot part 2](https://github.com/InformationIntegrationGroup/saam-lod/blob/master/crm-models/sreenshot/WebConstituents-person-view2.png)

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

We need to talk with the museum experts about how to deal with it.

#### NationalityThesauri_URI
*PyTransform* 
```
if getValue("Nationality"):
    n=getValue("Nationality")
    if n.find("Unknown")>=0:
        return ""
    n=n.replace("(","")
    n=n.replace(")","")
    n=n.replace(" ","-")
    if n.find("?")<0:
        return "thesauri/nationality/"+n
else:
    return ""
```
*Mapping* `classLink` of `E74_Group1`

Note: We need to define thesauri for these different nationalities.

#### ProbablyNationalityThesauri_URI
*PyTransform* 
```
if getValue("Nationality"):
    n=getValue("Nationality")
    if n.find("Unknown")>=0:
        return ""
    n=n.replace("(","")
    n=n.replace(")","")
    n=n.replace(" ","-")
    if n.find("?")>=0:
        return "thesauri/nationality/"+(n.replace("?",""))
else:
    return ""
```
*Mapping* `classLink` of `E74_Group2`

Note:If the value of the nationality includes the character "?", we think it is the possible nationality of a person.

#### Appellation_URI
*PyTransform* 
```
return "person-institution/"+getValue("ConstituentID")+"/appellation/displayname"
```
*Mapping* `classLink` of `E82_Actor_Appellation1`

Note: Some people have many appellations, which are recorded in the table "WebConAltNames".We use different directories,such as appellation/displayname/ , appellation/VariantName ,and so on.



### Thesauri
#### Code_URI
*Definition Example*
```
   <crm:E55_Type rdf:about="http://collection.americanart.si.edu/id/thesauri/code/Verified">
       <rdf:type rdf:resource="http://www.w3.org/2004/02/skos/core#Concept"/>
       <skos:inScheme rdf:resource="http://colletcion.americanart.si.edu/id/thesauri/code"/>
       <skos:prefLabel>Verified</skos:prefLabel>
    </crm:E55_Type>
```
Note: We can define ontology to realize it. Which one is better?
```
     <owl:ObjectProperty rdf:about="http://collection.americanart.si.edu/id/ontologies#PE_code">
         <rdfs:domain rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E39_Actor"/>
        <rdfs:subPropertyOf rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E55_Type"/>
        <rdfs:label>person/institution code</rdfs:label>
    </owl:ObjectProperty>
```

#### NationalityThesauri_URI
[Click here to view the model](https://github.com/InformationIntegrationGroup/saam-lod/wiki/WebConstituents-Thesaurus#wiki-sample-data)

*Definition Example*
```
   <crm:E55_Type rdf:about="http://collection.americanart.si.edu/id/thesauri/nationality/American">
       <rdf:type rdf:resource="http://erlangen-crm.org/current#E74_Group"/>
       <rdf:type rdf:resource="http://www.w3.org/2004/02/skos/core#Concept"/>
       <skos:inScheme rdf:resource="http://collection.americanart.si.edu/id/thesauri/nationality"/>
       <skos:prefLabel>American</skos:prefLabel>
       <skos:topConceptOf rdf:resource="http://collection.americanart.si.edu/id/thesauri/nationality"/>
   </crm:E55_Type> 
```

*Distinct Values*
```
American
American?
Argentine
Armenian
Australian
Austrian
Austrian?
Belgian
Bohemian
Brazilian
British
Burmese
Canadian
Chilean
Chinese
Cuban
Czechoslovakian
Danish
Dutch
English
English?
European
Flemish
French
German
German and French
German?
Greek
Indian
Iranian
Irish
Israeli
Italian
Italian or Spanish
Italian-Swiss
Italian?
Japanese
Javanese
Luxembourgeois
Mexican
Norwegian
Panamanian
Persian
Peruvian?
Polish
Puerto Rican
Roman
Russian
Scottish
South African
South American?
Spanish
Spanish (New Spain)
Swedish
Swiss
Taiwanese
Turkish
Unknown
Uruguayan
Venezuelan
Welsh
Yugoslavian
```
Note:
* The blank space and brackets(such as "(",")")  are placed by "-". 
* The values of nationality include "Unknown". We  replace "Unknown" by null.
* The question mark ("?") is placed by null.
* We create a table including different nationalities, and build a model for it. Karma can be used to create the thesauri. Apache Any23 can be used to convert the document of Turtle format to rdfxml format. But now we create the thesauri by manual.




### Object Properties


Source `E21_Person1` property `P107i_is_current_or_former_member_of` target `E74_Group1`

Source `E21_Person1` property `PE_probably_is_current_or_former_member_of` target `E74_Group2`

Source `E21_Person1` property `P1_is_identified_by` target `E82_Actor_Appellation1`

Source `E21_Person1` property `P48_has_preferred_identifier` target `E42_Identifier1` 

Source `E82_Actor_Appellation1` property `rdfs:label` target `column "DisplayName"` 

Source `E82_Actor_Appellation1` property `PE_firstname` target `column "FirstName"` 

Source `E82_Actor_Appellation1` property `PE_lastname` target `column "LastName"`

Source `E82_Actor_Appellation1` property `PE_suffix` target `column "Suffix"` 

Source `E82_Actor_Appellation1` property `PE_nametitle` target `column "NameTitle"` 

Source `E42_Identifier1` property `rdfs:label` target `column "ConstituentID"`

###SAAM Ontology

#### PE_probably_is_current_or_former_member_of
```
   <owl:ObjectProperty rdf:about="http://collection.americanart.si.edu/id/ontologies#PE_probably_is_current_or_former_member_of">
        <rdfs:domain rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E39_Actor"/>
        <rdfs:range rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E74_Group"/>
        <rdfs:label>probably nationality</rdfs:label>
        <rdfs:comment>This is the probably nationality of an E39 Actor.  </rdfs:comment>
    </owl:ObjectProperty>

    <owl:ObjectProperty rdf:about="http://www.cidoc-crm.org/cidoc-crm#P107i_is_current_or_former_member_of">
        <rdfs:subPropertyOf rdf:resource="http://collection.americanart.si.edu/id/ontologies#PE_probably_is_current_or_former_member_of"/>
    </owl:ObjectProperty>
```
Note: The nationality of some person is not sure. So we define PE_probably_is_current_or_former_member_of.


#### PE_has_note_displaydate
```
   <owl:DatatypeProperty rdf:about="http://collection.americanart.si.edu/id/ontologies#PE_has_note_displaydate">
        <rdfs:domain rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E39_Actor"/>
        <rdfs:subPropertyOf rdf:resource="http://www.cidoc-crm.org/cidoc-crm#P3_has_note"/>
    </owl:DatatypeProperty>
```
Note: Because the column "displaydate" will be ignored, it is not needed any more.

#### PE_firstname
```
     <owl:DatatypeProperty rdf:about="http://collection.americanart.si.edu/id/ontologies#PE_firstname">
        <rdfs:domain rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E82_Actor_Appellation"/>
        <rdfs:subPropertyOf rdf:resource="http://www.w3.org/2000/01/rdf-schema#label"/>
    </owl:DatatypeProperty>
```

#### PE_lastname
```
    <owl:DatatypeProperty rdf:about="http://collection.americanart.si.edu/id/ontologies#PE_lastname">
        <rdfs:domain rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E82_Actor_Appellation"/>
        <rdfs:subPropertyOf rdf:resource="http://www.w3.org/2000/01/rdf-schema#label"/>
    </owl:DatatypeProperty>
```

#### PE_suffix
```
    <owl:DatatypeProperty rdf:about="http://collection.americanart.si.edu/id/ontologies#PE_suffix">
        <rdfs:domain rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E82_Actor_Appellation"/>
        <rdfs:subPropertyOf rdf:resource="http://www.w3.org/2000/01/rdf-schema#label"/>
    </owl:DatatypeProperty>
```


#### PE_nametitle
```
    <owl:DatatypeProperty rdf:about="http://collection.americanart.si.edu/id/ontologies#PE_nametitle">
        <rdfs:domain rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E82_Actor_Appellation"/>
        <rdfs:subPropertyOf rdf:resource="http://www.w3.org/2000/01/rdf-schema#label"/>
    </owl:DatatypeProperty>
``` 

#### PE_alphasortname
```
    <owl:DatatypeProperty rdf:about="http://collection.americanart.si.edu/id/ontologies#PE_alphasortname">
        <rdfs:domain rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E82_Actor_Appellation"/>
        <rdfs:subPropertyOf rdf:resource="http://www.w3.org/2000/01/rdf-schema#label"/>
    </owl:DatatypeProperty>
```
Note: Because the column "alphasortname" will be ignored, it is not needed any more.

### RDF Example
```
<person-institution/2/appellation/displayname> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E82_Actor_Appellation> .
<person-institution/2/appellation/displayname> <http://collection.americanart.si.edu/id/ontologies#PE_firstname> "George" .
<person-institution/2/appellation/displayname> <http://collection.americanart.si.edu/id/ontologies#PE_lastname> "Aarons" .
<person-institution/2/appellation/displayname> <http://www.w3.org/2000/01/rdf-schema#label> "George Aarons" .
<person-institution/2> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E21_Person> .
<thesauri/nationality/American> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E74_Group> .
<person-institution/2> <http://www.cidoc-crm.org/cidoc-crm/P107i_is_current_or_former_member_of> <thesauri/nationality/American> .
<person-institution/2> <http://www.cidoc-crm.org/cidoc-crm/P1_is_identified_by> <person-institution/2/appellation/displayname> .
<person-institution/2/id> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E42_Identifier> .
<person-institution/2> <http://www.cidoc-crm.org/cidoc-crm/P48_has_preferred_identifier> <person-institution/2/id> .
<person-institution/2/id> <http://www.w3.org/2000/01/rdf-schema#label> "2" .
```


### Question

* The table includes the nationality of a person. There are two values that are different from others, which are "German and French", and "Italian or Spanish". Now we deal with them just like others. We define "German-and-French",and "Italian-or-Spanish". Do we need to manually deal with them(use two sentence to deal with the situation)? 

* If a nationality inludes  a question mark `?`, we regard it as the probably nationality. Is it correct?

* We ignored the column `displaydate` and the column `AlphaSort`. Are they needed?

* We ignored the column `Code`. Is it needed?

* Do we need to add the following sentences for the PersonInstitution_URI:
```
<rdf:type rdf:resource="http://www.w3.org/2004/02/skos/core#Concept"/>
<skos:inScheme rdf:resource="http://collection.americanart.si.edu/id/person-institution"/>
```