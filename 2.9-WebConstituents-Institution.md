### Sample Data

```
ConstituentID,AlphaSort,DisplayName,BeginDate,EndDate,DisplayDate,Code,Nationality,ConstituentType
534,"John T. Bowen and Company", "John T. Bowen and Company",1801,2001,"n.d.","Candidate","American","Institution"
```

ConstituentID | AlphaSort | DisplayName | BeginDate | EndDate | DisplayDate | Code | Nationality | ConstituentType
--- | --- | --- | --- | --- | --- | --- | --- | --- |
534 | John T. Bowen and Company | John T. Bowen and Company | 1801 | 2001 | n.d. | Candidate | American | Institution |
863 | Childs and Inman | Childs and Inman | 1730 | 1935 | active ca. 1830-ca. 1835 | Provisional | American | Institution |


Note: 
* We creates a view named WebConstituents-institution_view to extract institutions data from the table WebConstituents. The columns FirstName, LastName, Suffix, and NameTitle are ignored. And only one record has values of FirstName and LastName, which is about "Edward Lambert". Is it an individual or an institution?

* We ignored the column code and the column DisplayDate by this time.

* The models of the people and the institution are similar. We can use the super classes to unify the two models. The differences are:

  link or property | Person | Institution | unify
--- | --- | --- | --- | 
  PersonInstitution_URI | E21_Person | E40_Legal_Body | E39_Actor |
  Birth_URI | E67_Birth | E63_Beginning_of_Existence | E63_Beginning_of_Existence  |
  Death_URI | E68_Death | E64_End_of_Excistence | E64_End_of_Excistence |
  property | P98i_was_born | P92i_was_brought_into_existence_by | P92i_was_brought_into_existence_by |
  property | P100i_died_in | P93i_was_taken_existence_by | P93i_was_taken_existence_by |

#### PersonInstitution_URI
*PyTransform* 
```
return "person-institution/"+getValue("ConstituentID")
```
*Mapping* `classLink` of `crm:E40_Legal_Body1`

#### PersonInstitutionIdentifier_URI
#### NationalityThesauri_URI
#### ProbablyNationalityThesauri_URI
#### Appellation_URI
see [same as WebConstituents ](https://github.com/InformationIntegrationGroup/saam-lod/wiki/WebConstituents  )

#### Birth_URI
*PyTransform* 
```
if getValue("BeginDate"):
    if int (getValue("BeginDate"))>0:
        return "person-institution/"+getValue("ConstituentID")+"/birth"
    else:
        return ""
else:
    return ""
```
*Mapping* `classLink` of `crm:E63_Beginning_of_Existence1`

#### Death_URI
*PyTransform* 
```
if getValue("EndDate"):
    if int (getValue("EndDate"))>0:
        return "person-institution/"+getValue("ConstituentID")+"/death"
    else:
        return ""
else:
    return ""
```
*Mapping* `classLink` of `crm:E64_End_of_Existence1`

#### BeginDate_URI
*PyTransform* 
```
if getValue("Birth_URI"):
    return "person-institution/"+getValue("ConstituentID")+"/birth/date"
else:
    return ""
```
*Mapping* `classLink` of `E52_Time-Span1`

#### EndDate_URI
*PyTransform* 
```
if  getValue("Death_URI"):
    return "person-institution/"+getValue("ConstituentID")+"/death/date"
else:
    return ""
```
*Mapping* `classLink` of `E52_Time-Span2`

### Object Properties

Source `E40_Legal_Body1` property `P107i_is_current_or_former_member_of` target `E74_Group1`

Source `E40_Legal_Body1` property `PE_probably_is_current_or_former_member_of` target `E74_Group2`

Source `E40_Legal_Body1` property `P1_is_identified_by` target `E82_Actor_Appellation1`

Source `E40_Legal_Body1` property `P48_has_preferred_identifier` target `E42_Identifier1` 

Source `E82_Actor_Appellation1` property `rdfs:label` target `column "DisplayName"` 

Source `E42_Identifier1` property `rdfs:label` target `column "ConstituentID"`

Source `E40_Legal_Body1` property `P92i_was_brought_into_existence_by` target `E63_Beginning_of_Existence1`

Source `E40_Legal_Body1` property `P93i_was_taken_out_of_existence_by` target `E64_End_of_Existence1` 

Source `E63_Beginning_of_Existence1` property `P4_has_time-span` target `E52_Time-Span1`

Source `E52_Time-Span1` property `P82_at_some_time_within` target `column "BeginDate"`

Source `E64_End_of_Existence1` property `P4_has_time-span` target `E52_Time-Span2`  

Source `E52_Time-Span2` property `P82_at_some_time_within` target `column "EndDate"`

### RDF Example
```
<person-institution/534> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E40_Legal_Body> .
<thesauri/nationality/American> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E74_Group> .
<person-institution/534> <http://www.cidoc-crm.org/cidoc-crm/P107i_is_current_or_former_member_of> <thesauri/nationality/American> .
<person-institution/534/appellation/displayname> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E82_Actor_Appellation> .
<person-institution/534> <http://www.cidoc-crm.org/cidoc-crm/P1_is_identified_by> <person-institution/534/appellation/displayname> .
<person-institution/534/id> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E42_Identifier> .
<person-institution/534> <http://www.cidoc-crm.org/cidoc-crm/P48_has_preferred_identifier> <person-institution/534/id> .
<person-institution/534/birth> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E63_Beginning_of_Existence> .
<person-institution/534> <http://www.cidoc-crm.org/cidoc-crm/P92i_was_brought_into_existence_by> <person-institution/534/birth> .
<person-institution/534/death> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E64_End_of_Existence> .
<person-institution/534> <http://www.cidoc-crm.org/cidoc-crm/P93i_was_taken_out_of_existence_by> <person-institution/534/death> .
<person-institution/534/death/date> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E52_Time-Span> .
<person-institution/534/death/date> <http://www.cidoc-crm.org/cidoc-crm/P82_at_some_time_within> "2001" .
<person-institution/534/death> <http://www.cidoc-crm.org/cidoc-crm/P4_has_time-span> <person-institution/534/death/date> .
<person-institution/534/id> <http://www.w3.org/2000/01/rdf-schema#label> "534" .
<person-institution/534/appellation/displayname> <http://www.w3.org/2000/01/rdf-schema#label> "John T. Bowen and Company" .
<person-institution/534/birth/date> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E52_Time-Span> .
<person-institution/534/birth/date> <http://www.cidoc-crm.org/cidoc-crm/P82_at_some_time_within> "1801" .
<person-institution/534/birth> <http://www.cidoc-crm.org/cidoc-crm/P4_has_time-span> <person-institution/534/birth/date> .
```
