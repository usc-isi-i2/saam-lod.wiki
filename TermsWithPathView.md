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
else:
    return ""
```
*Mapping* `classLink` of `E22_Man-Made_Object1`

#### TermURI
*PyTransform* 
```
type=getValue("ThesXrefType")
type=type.replace(" ","_")
type=type.replace(",","_")
type=type.replace(".","_")
if(type.find("not_assigned")<0 and type.find("Not_Assigned")<0):
    return "thesauri/term/"+type+"/"+getValue("TermID")
else:
    return ""
```
*Mapping* `classLink` of `E55_Type1`


### Thesauri
#### Term_URI
*Definition example*

[term thesauri ](https://github.com/InformationIntegrationGroup/saam-lod/wiki/TermsWithPathView-Thesauri)

Note:There are about 17000 different terms. The thesauri for them is not complete.

### Object Properties

Source `E22_Man-Made_Object1` property `P129_is_about` target `E55_Type1`


### RDF Example
```
<object/1984.124.1> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E22_Man-Made_Object> .
<thesauri/term/Mark_Type/2027520> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E55_Type> .
<object/1984.124.1> <http://www.cidoc-crm.org/cidoc-crm/P129_is_about> <thesauri/term/Mark_Type/2027520> .
```

### Question
* This table includes many columns. We want to know which columns are needed to be published and their meanings.