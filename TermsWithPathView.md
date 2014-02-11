### Sample Data

```
ThesXrefType,TermMasterID,TableID,ID,ThesXrefTypeID,ThesXrefTableID,DisplayOrder,Remarks,Active,TermID,LocalTerm,CandidateTerm,Approved,PathTerm,objectnumber
"Mark Type", 1545096,108,1,3,343,NULL,NULL,1,2027520,1,0,1, "Authorities\Attributes\Objects\Mark,Type\signature", 1984.124.1
"Medium",1545098,108,1,4,343,NULL,NULL,1,2027523,1,0,1,"Authorities\Attributes\Objects\Medium\PAINT\GOUACHE",1984.124.1																																																																																																																																																																																																																																																	
```

ThesXrefType | TermMasterID | TableID | ID | ThesXrefTypeID | ThesXrefTableID | DisplayOrder | Remarks | Active | TermID | LocalTerm | CandidateTerm | Approved | PathTerm | objectnumber | 
--- | --- | --- | --- | --- |--- | --- | --- | --- | --- |--- | --- | --- | --- | --- |
Mark Type | 1545096 | 108 | 1 | 3 | 343 | NULL | NULL | 1 | 2027520 | 1 | 0 | 1 | Authorities\Attributes\Objects\Mark Type\signature | 1984.124.1
Medium | 1545098 | 108 | 1 | 4 | 343 | NULL | NULL | 1 | 2027523 | 1 | 0 | 1 | Authorities\Attributes\Objects\Medium\PAINT\GOUACHE | 1984.124.1 |

Note: A view is built to insert the column name "objectnumber". There are many columns that we did not understand. We ignored them for now.
___

### Semantic Types
#### Object_URI
*PyTransform* 
```
if getValue("objectnumber").find("NULL")<0:
    return "object/"+getValue("objectnumber")
```
*Mapping* `classLink` of `E22_Man-Made_Object1`

#### TermURI
*PyTransform* 
```
type=getValue("ThesXrefType")
type=type.replace(" ","_")
type=type.replace(",","_")
type=type.replace(".","_")
if(type.find("not")<0):
    return "thesauri/term/"+type+"/"+getValue("TermID")
```
*Mapping* `classLink` of `E55_Type1`
*Mapping* `classLink` of `skos：Concept1`

#### TermInScheme_URI
*PyTransform* 
```
type=getValue("ThesXrefType")
type=type.replace(" ","_")
type=type.replace(",","_")
type=type.replace(".","_")
return "http://collecion.americanart.si.edu/id/thesauri/term/"+type
```
*Mapping* `classLink` of `skos:Concept1`

Note: It is used in creating the thesauri.

### Thesauri
#### Term_URI
*Definition example*
```
<http://collecion.americanart.si.edu/id/thesauri/term/Subject_Specific/2031290> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E55_Type> .
<http://collecion.americanart.si.edu/id/thesauri/term/Subject_Specific> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/2008/05/skos#ConceptScheme> .
<http://collecion.americanart.si.edu/id/thesauri/term/Subject_Specific/2031290> <http://www.w3.org/2008/05/skos#inScheme> <http://collecion.americanart.si.edu/id/thesauri/term/Subject_Specific> .
<http://collecion.americanart.si.edu/id/thesauri/term/Subject_Specific/2031290> <http://www.w3.org/2008/05/skos#prefLabel> "Portrait maleGrant, Ulysses S." .
<http://collecion.americanart.si.edu/id/thesauri/term/Subject_Specific/2031290> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/2008/05/skos#Concept> .
<http://collecion.americanart.si.edu/id/thesauri/term/Subject_Specific/2031290> <http://www.w3.org/2008/05/skos#topConceptOf> <http://collecion.americanart.si.edu/id/thesauri/term/Subject_Specific> .
```
Note:There are about 17000 different terms. The thesauri for them is not complete.

### Object Properties

Source `E22_Man-Made_Object1` property `P129_is_about` target `E55_Type1`

Source `E55_Type1` property `skos:prefLabel` target `column "Keyword" `

Source `E55_Type1` property `skos：inScheme` target  `TermInScheme_URI `

Source `E55_Type1` property `skos#topConceptOf` target  `TermInScheme_URI `
