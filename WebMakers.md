### Sample Data

```
ConstituentID,ObjectID,Maker,DisplayName,DisplayDate,DisplayOrder,Role,Prefix,Suffix,AlphaSort,Displayed,	LastName,FirstName,NameTitle,all artists,object number
195,824,"Bacon, Peggy",	"Peggy Bacon","born Ridgefield, CT 1895-died Kennebunk, ME", 1987,1, "Artist",			"Bacon", "Peggy",1,"Bacon","Peggy", "", "Peggy Bacon","1974.86.1"
```

ConstituentID  | ObjectID  | Maker  | DisplayName  | DisplayDate  | DisplayOrder  | Role  | Prefix  | Suffix  | AlphaSort  | Displayed  | 	LastName  | FirstName  | NameTitle  | all artists  | object number
--- | --- | --- |--- | --- | --- |--- | --- | --- |--- | --- | --- |--- | --- | --- | ---|
195  | 824  | "Bacon  |  Peggy"  | 	"Peggy Bacon"  | "born Ridgefield  |  CT 1895-died Kennebunk  |  ME"  |  1987  | 1  |  "Artist"  | "Bacon"  |  "Peggy"  | 1  | "Bacon"  | "Peggy"  |  ""  |  "Peggy Bacon"  | "1974.86.1" |
___

### Semantic Types
#### PersonInstitution_URI
*PyTransform* 
```
return "person-institution/"+getValue("ConstituentID")
```
*Mapping* `classLink` of `E21_Person1`


#### Object_URI
*PyTransform* 
```
return "object/"+getValue("objectnumber")
```
*Mapping* `classLink` of `E22_Man-Made_Obejct1`

#### Object_URI
*PyTransform* 
```
return "object/"+getValue("objectnumber")
```
*Mapping* `classLink` of `E22_Man-Made_Obejct1`

#### Production_URI
*PyTransform* 
```
return "object/"+getValue("ObjectID")+"/production"
```
*Mapping* `classLink` of `E12_Production1`

### thesauri
#### Role_URI
*Definition example*

```

```
Note: We create a table including different name types. Karma is used to create the thesauri. Apache Any23 is used to convert the document of Turtle format to rdfxml format.

### Object Properties

Source `E21_Person1` property `P1_is_identified_by` target `E82_Actor_Appellation1`





### SAAM Ontology

#### 
```
 
```