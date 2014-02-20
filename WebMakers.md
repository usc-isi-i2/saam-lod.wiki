### Sample Data

```
ConstituentID,ObjectID,Maker,DisplayName,DisplayDate,DisplayOrder,Role,Prefix,Suffix,AlphaSort,Displayed,	LastName,FirstName,NameTitle,all artists,object number
195,824,"Bacon, Peggy",	"Peggy Bacon","born Ridgefield, CT 1895-died Kennebunk, ME 1987",1, "Artist","",""			"Bacon", "Peggy","","",1,"Bacon , Peggy", "", "Peggy Bacon","1974.86.1"
```

ConstituentID  | ObjectID  | Maker  | DisplayName  | DisplayDate  | DisplayOrder  | Role  | Prefix  | Suffix  | AlphaSort  | Displayed  | 	LastName  | FirstName  | NameTitle  | all artists  | object number
--- | --- | --- |--- | --- | --- |--- | --- | --- |--- | --- | --- |--- | --- | --- | ---|
195  | 824  | Bacon , Peggy  | Peggy Bacon | born Ridgefield, CT 1895-died Kennebunk, ME 1987  | 1  |  Artist |  |  | Bacon, Peggy  | 1 | Bacon  | Peggy  |   |  Peggy Bacon  | 1974.86.1 
1063 | 6032 | Culver, Charles |	Charles Culver | born Chicago, Heights, IL 1908-died Bellaire, MI 1967 | 1 | Artist | | | Culver, Charles | 1 | Culver | Charles | |Charles Culver | |	
___

Note:
* This table is used to link artists (or institutions) to their object records. Both the WebMakers table and the Webconstituents table have the artists names but the Webmakers table contains NEA artists that we do not to link to for copyright reasons and none of these artists link to any object anyway. This table is only used as a link between those artists and their works. So we ignores columns that are about the names, which are  Maker, DisplayName, DisplayDate, Prefix, Suffix, AlphaSort, LastName, FirstName, NameTitle, and all artists. 
 * The column named "DisplayOrder" is ignored because we think it is only about the display order of the artists.
* The objects(amount 84954) in this table is not consistency with the objects in the table WebObjCaption (amount 41720). We ignored the objects that are not included in the table WebObjCaption.
* A view named dbo.WebMakers_view is created to add the column "objectnumber" and the column "ConstituentType". The view only includes the records that their objectnumber are not null.
```
CREATE VIEW [dbo].[WebMakers_view]
AS
SELECT     *  FROM        
 (SELECT     cbev2.WebMakers.*, 
             cbev2.WebObjCaption.objectnumber,
             cbev2.WebConstituents.ConstituentType
  FROM       (cbev2.WebMakers LEFT OUTER JOIN
             cbev2.WebObjCaption ON cbev2.WebMakers.ObjectID = cbev2.WebObjCaption.ObjectID ) LEFT OUTER JOIN
             cbev2.WebConstituents ON cbev2.WebMakers.ConstituentID = cbev2.WebConstituents.ConstituentID
)
WHERE     (objectnumber IS NOT NULL)
```


### Model Screenshot

[Click here to view the model screen shot.](https://github.com/InformationIntegrationGroup/saam-lod/blob/master/crm-models/sreenshot/WebMakers.png)

### Semantic Types
#### PersonInstitution_URI
*PyTransform* 
```
return "person-institution/"+getValue("ConstituentID")
```
*Mapping* `classLink` of `E39_Actor`

Note: Because artists and institutions are involved, so we use "E39_Actor" as the classLink.


#### Object_URI
*PyTransform* 
```
if (getValue("objectnumber"):
    return "object/"+getValue("objectnumber")
else:
    return ""
```
*Mapping* `classLink` of `E22_Man-Made_Obejct1`

#### Production_URI
*PyTransform* 
```
return "object/"+getValue("ObjectID")+"/production"
```
*Mapping* `classLink` of `E12_Production1`

#### RoleAssociation_URI
*PyTransform* 
```
role=+getValue("Role").replace(" ","-")
return "object/"+getValue("objectnumber")+"/production/association/"+role
```
*Mapping* `classLink` of `EE_Association1`

#### Role_URI
*PyTransform* 
```
role=getValue("Role").replace(" ","-")
return "thesauri/role/"+role
```
*Mapping* `classLink` of `E55_Type1`

#### Property_URI
*Value* 
```
http://www.cidoc-crm.org/cidoc-crm/P14_carried_out
```
*Mapping* `classLink` of `rdf:Property1`


### Thesauri
#### Role_URI
*Definition Example*
```
<rdf:Description rdf:about="http://collection.americanart.si.edu/id/thesauri/role">
  <rdf:type rdf:resource="http://www.w3.org/2008/05/skos#ConceptScheme"/>
</rdf:Description>

<rdf:Description rdf:about="http://collection.americanart.si.edu/id/thesauri/role/Sound">
  <rdf:type rdf:resource="http://www.cidoc-crm.org/cidoc-crm/E55_Type"/>
  <inScheme xmlns="http://www.w3.org/2008/05/skos#" rdf:resource="http://collection.americanart.si.edu/id/thesauri/role"/>
  <prefLabel xmlns="http://www.w3.org/2008/05/skos#">Sound</prefLabel>
  <rdf:type rdf:resource="http://www.w3.org/2008/05/skos#Concept"/>
  <topConceptOf xmlns="http://www.w3.org/2008/05/skos#" rdf:resource="http://collection.americanart.si.edu/id/thesauri/role"/>
</rdf:Description>
```
*Distinct Values*
```
Engraver
Art Director
Modeler
Workshop
Remodeler
Manufacturer
Sound
Caster
Glassblower
Lithographer
Founder
Colorist
Photographer
Designer
Fabricator
Typographer
Inventor
Artist
Distributor
Papermaker
Commissioner
Retailer
Publisher
Assistant
Author
Printer
```
Note: We create a view including different roles, and build a model to generate the thesauri. Karma is used to generate the initial RDF file. Apache Any23 is used to convert it to a rdfxml file.

### Object Properties

Source `E12_Production1` property `crm:P108_has_produced` target `E22_Man-Made_Object1` 

Source `E12_Production1` property `crm:P14_carried_out_by` target `E39_Actor1` 

Source `EE_Association1` property `crm:P140_assigned_attribute_to` target `E39_Actor1`

Source `EE_Association1` property `crm:P141_assigned` target `E12_Production1`

Source `EE_Association1` property `crm:P2_has_type` target `E55_Type1`

Source `EE_Association1` property `PE_property` target `rdf:Property1`

Note: In the British Museum Ontology, "P141_assigned" is used to "E39_Actor". In our design, "P140_assiged_attribute_to" is used instead. Because we think the role is an attribute of an artist.

### SAAM Ontology

#### PE_property
```
  <owl:ObjectProperty rdf:about="http://collection.americanart.si.edu/id/ontologies/PE_property">
       <rdfs:domain rdf:resource="http://collection.americanart.si.edu/id/ontologies/EE_Association"/>
       <rdfs:label>property</rdfs:label>
       <rdfs:comment>This is to be used with EE_Association in order to assign attributes to subproperties of CRM asserted in the  Ontology</rdfs:comment>
    </owl:ObjectProperty>
```

#### EE_Association
```
 <owl:Class rdf:about="http://collection.americanart.si.edu/id/ontologies/EE_Association">
        <rdfs:subClassOf rdf:resource="http://erlangen-crm.org/current/E13_Attribute_Assignment"/>
        <rdfs:comment>This is a specialisation of Attribute Assignment in order to assign attributes and typing of properties which are sub properties / specialisations of CRM asserted in the  ontology</rdfs:comment>
 </owl:Class>
```
Note: They are used to realize the relationship among production, artist, object and role, which is like "A person or an institution took part in the production of an object as the role of artist".

### RDF Example
```
<object/1974.86.1/production> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E12_Production> .
<object/1974.86.1> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E22_Man-Made_Object> .
<object/1974.86.1/production> <http://www.cidoc-crm.org/cidoc-crm/P108_has_produced> <object/1974.86.1> .
<person-institution/195> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E39_Actor> .
<object/1974.86.1/production> <http://www.cidoc-crm.org/cidoc-crm/P14_carried_out_by> <person-institution/195> .
<object/1974.86.1/production/association/Artist> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://collection.americanart.si.edu/id/ontologies/EE_Association> .
<http://www.cidoc-crm.org/cidoc-crm/P14_carried_out_by> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/1999/02/22-rdf-syntax-ns#Property> .
<object/1974.86.1/production/association/Artist> <http://collection.americanart.si.edu/id/ontologies/PE_property> <http://www.cidoc-crm.org/cidoc-crm/P14_carried_out_by> .
<object/1974.86.1/production/association/Artist> <http://www.cidoc-crm.org/cidoc-crm/P141_assigned> <object/1974.86.1/production> .
<thesauri/role/Artist> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E55_Type> .
<object/1974.86.1/production/association/Artist> <http://www.cidoc-crm.org/cidoc-crm/P2_has_type> <thesauri/role/Artist> .
<object/1974.86.1/production/association/Artist> <http://www.cidoc-crm.org/cidoc-crm/P140_assigned_attribute_to> <person-institution/195> .

```

### Further Discussion
* Some objects don't have object numbers. But in the WebObjCaption table, every object has an object number. Where are these objects from?
* In our design, we don't consider the sub productions.