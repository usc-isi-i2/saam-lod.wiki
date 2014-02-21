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
* We create a view named WebConstituents-institution_view to extract institutions data from the table WebConstituents. The columns FirstName, LastName, Suffix, and NameTitle are ignored. And only one record has values of FirstName and LastName, which is about "Edward Lambert". Is it an individual or an institution?

* The models of the people and the institution are similar. We can use the super classes to unify the two models. The differences are:

  link or property | Person | Institution | unify
--- | --- | --- | --- | 
  PersonInstitution_URI | E21_Person | E40_Legal_Body | E39_Actor |
  Birth_URI | E67_Birth | E63_Beginning_of_Existence | E63_Beginning_of_Existence  |
  Death_URI | E68_Death | E64_End_of_Excistence | E64_End_of_Excistence |
  property | P98i_was_born | P92i_was_brought_into_existence_by | P92i_was_brought_into_existence_by |
  property | P100i_died_in | P93i_was_taken_existence_by | P93i_was_taken_existence_by |

#### PersonInstitution_URI
#### PersonInstitutionIdentifier_URI
#### NationalityThesauri_URI
#### ProbablyNationalityThesauri_URI
#### Appellation_URI
see [same as WebConstituents ](https://github.com/InformationIntegrationGroup/saam-lod/wiki/WebConstituents  )