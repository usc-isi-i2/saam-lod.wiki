### Sample Data

```
ConstituentID,FirstName,LastName,NameType,NameTitle,Suffix

726,"Govert","Camphuysen","Variant Name","","I"
896,"Claude","Clark","Variant Name","","Sr."
```

ConstituentID | FirstName | LastName | NameType | NameTitle | Suffix
--- | --- | --- | --- | --- | --- |
726 |  Govert  |  Camphuysen  |  Variant Name  |    |  I. 
896 |  Claude  |  Clark  |  Variant Name  |    |  Sr. |
___

### Model Screenshot
[Click here to view the model screenshot](https://github.com/InformationIntegrationGroup/saam-lod/blob/master/crm-models/sreenshot/WebConAltNames.png)
### Semantic Types
#### PersonInstitution_URI
*PyTransform* 
```
return "person-institution/"+getValue("ConstituentID")
```
*Mapping* `classLink` of `E21_Person1`

#### Appellation_URI
*PyTransform* 
```
nameType=getValue("NameType")
nameType=nameType.replace(" ","-")
nameType=nameType.replace("/","-")
return "person-institution/"+getValue("ConstituentID")+"/appelletion/"+nameType
```
*Mapping* `classLink` of `E82_Actor_Appellation1`

#### NameType_URI
*PyTransform* 
```
s=getValue("NameType")
s=s.replace(" ","-")
s=s.replace("/","-")
return "thesauri/nametype/"+s
```
*Mapping* `classLink` of `E55_Type1`

### Thesauri
#### NameType_URI
*Definition Example*
```
   <crm:E55_Type rdf:about="http://collection.americanart.si.edu/id/thesauri/nametype//Birth-or-Maiden-Name">
       <rdf:type rdf:resource="http://www.w3.org/2004/02/skos/core#Concept"/>
       <skos:inScheme rdf:resource="http://collection.americanart.si.edu/id/thesauri/nametype"/>
       <skos:prefLabel>Birth or Maiden Name</skos:prefLabel>
   </crm:E55_Type>
```
```
<rdf:Description rdf:about="http://collection.americanart.si.edu/id/thesauri/nametype/Birth-or-Maiden-Name">
	<rdf:type rdf:resource="http://www.w3.org/2008/05/skos#Concept"/>
</rdf:Description>

<rdf:Description rdf:about="http://collection.americanart.si.edu/id/thesauri/nametype">
	<rdf:type rdf:resource="http://www.w3.org/2008/05/skos#ConceptScheme"/>
</rdf:Description>

<rdf:Description rdf:about="http://collection.americanart.si.edu/id/thesauri/nametype/Birth-or-Maiden-Name">
	<topConceptOf xmlns="http://www.w3.org/2008/05/skos#" rdf:resource="http://collection.americanart.si.edu/id/thesauri/nametype"/>
	<rdf:type rdf:resource="http://www.cidoc-crm.org/cidoc-crm/E55_Type"/>
	<inScheme xmlns="http://www.w3.org/2008/05/skos#" rdf:resource="http://collection.americanart.si.edu/id/thesauri/nametype"/>
	<prefLabel xmlns="http://www.w3.org/2008/05/skos#">Birth or Maiden Name</prefLabel>
</rdf:Description>
```

*Distinct Values*
```
Pseudonym
Later Name
former name
Preferred w/o accents
Married Name
Conferred Name
Birth or Maiden Name
Variant Name
NEA application name
```
Note: 
* We create a view used to extract different name types,and build a model to generate the thesauri. Karma is used to create the initial RDF file. Apache Any23 is used to convert it to a rdfxml file.
* The blank space and "/" are  replace by "-".

### Object Properties

Source `E21_Person1` property `P1_is_identified_by` target `E82_Actor_Appellation1`

Source `E82_Actor_Appellation1` property `PE_has_type_name`  target `E55_Type1` .

Source `E82_Actor_Appellation1` property `rdfs:label` target `column "NameLabel"` 

Source `E82_Actor_Appellation1` property `PE_firstname` target `column "FirstName"` 

Source `E82_Actor_Appellation1` property `PE_lastname` target `column "LastName"`

Source `E82_Actor_Appellation1` property `PE_suffix` target `column "Suffix"` 

Source `E82_Actor_Appellation1` property `PE_nametitle` target `column "NameTitle"`

Note: We add a new column named NameLabel to the table.
*  NameLabel
*PyTransform* 
```
name=""
if getValue("NameTitle"):
    name=name+getValue("NameTitle").strip()
if getValue("FirstName"):
    name=name+" "+getValue("FirstName").strip()
if getValue("LastName"):
    name=name+" "+getValue("LastName").strip()
if getValue("Suffix"):
    name=name+" "+getValue("Suffix").strip()
return name
```

### SAAM Ontology

#### PE_has_type_name
```
   <owl:ObjectProperty rdf:about="http://collection.americanart.si.edu/id/ontologies#PE_has_type_name">
        <rdfs:domain rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E21_Person"/>
        <rdfs:subPropertyOf rdf:resource="http://www.cidoc-crm.org/cidoc-crm#P2_has_type"/>
        <rdfs:label>name type</rdfs:label>
    </owl:ObjectProperty>
```

### PDF Sample
```
<person-institution/726/appelletion/Variant-Name> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E82_Actor_Appellation> .
<person-institution/726/appelletion/Variant-Name> <http://collection.americanart.si.edu/id/ontologies#PE_firstname> "Govert" .
<thesauri/nametype/Variant-Name> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E55_Type> .
<person-institution/726/appelletion/Variant-Name> <http://collection.americanart.si.edu/id/ontologies#PE_has_type_name> <thesauri/nametype/Variant-Name> .
<person-institution/726/appelletion/Variant-Name> <http://collection.americanart.si.edu/id/ontologies#PE_lastname> "Camphuysen" .
<person-institution/726/appelletion/Variant-Name> <http://collection.americanart.si.edu/id/ontologies#PE_suffix> "I" .
<person-institution/726/appelletion/Variant-Name> <http://www.w3.org/2000/01/rdf-schema#label> " Govert Camphuysen I" .
<person-institution/726> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E21_Person> .
<person-institution/726> <http://www.cidoc-crm.org/cidoc-crm/P1_is_identified_by> <person-institution/726/appelletion/Variant-Name> .
```